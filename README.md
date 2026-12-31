# @gr8monk3ys/next-kit

The server code I kept rewriting in every Next.js app, written once: rate limiting, Stripe, and auth guards for Better Auth and Clerk.

The rate limiter is the part to read. The obvious way to write one keys on the first entry of `x-forwarded-for`, and that entry is whatever the caller typed. Change it on every request and you are never limited. This one reads the entry your own edge added:

```ts
import { createRateLimiter } from "@gr8monk3ys/next-kit/rate-limit";

const limiter = createRateLimiter({ limit: 2, windowMs: 60_000 });

for (const forged of ["1.1.1.1", "2.2.2.2", "3.3.3.3"]) {
  const request = new Request("https://app.example/api", {
    headers: { "x-forwarded-for": `${forged}, 203.0.113.7` },
  });
  const { ok, remaining } = await limiter.checkRequest(request);
  console.log(forged, ok ? "allowed" : "blocked", remaining);
}
```

```text
1.1.1.1 allowed 1
2.2.2.2 allowed 0
3.3.3.3 blocked 0
```

Three forged addresses, one bucket.

## What is in it

| Import | What you get | Needs |
| --- | --- | --- |
| `/rate-limit` | Fixed-window limiter with memory, Redis and Postgres stores | nothing |
| `/stripe` | A client built on first use, checkout, billing portal, webhook verification | `stripe` |
| `/auth/better-auth` | `requireUser`, `requireRole`, `getUserOrNull`, `hasRole` | `better-auth`, `next` |
| `/auth/clerk` | The same four, kept for apps already on Clerk | `@clerk/nextjs` |

The limiter and the guards speak the Web `Request` and `Response` types, so the same code runs in a route handler, in middleware, or in a plain test.

## Install

It is not on npm. Point your `package.json` at a commit:

```json
{
  "dependencies": {
    "@gr8monk3ys/next-kit": "https://github.com/gr8monk3ys/next-kit/archive/90da158d7ad628c9ce16c5e522c8990cffa1a1f4.tar.gz"
  }
}
```

That is version 0.3.0, which has no release tag yet. The newest tag, `v0.2.0`, does not have the Better Auth guards.

Then in `next.config.*`:

```js
transpilePackages: ["@gr8monk3ys/next-kit"],
```

That line is required: `import` resolves to the TypeScript source, and this is how you tell Next.js to compile it. `require` resolves to the compiled `dist/`, so Jest and other CommonJS consumers need no setup.

## Use it

```ts
import { withRateLimit } from "@gr8monk3ys/next-kit/rate-limit";

export const GET = withRateLimit(
  async (request: Request) => Response.json({ ok: true }),
  { limit: 60, windowMs: 60_000, prefix: "general" },
);
```

Over the limit, the caller gets a 429 with `retry-after` and `x-ratelimit-*` headers.

```ts
import { constructWebhookEvent } from "@gr8monk3ys/next-kit/stripe";

export async function POST(request: Request) {
  // Reads the raw body itself, so the signature still verifies.
  const event = await constructWebhookEvent(request);
  // ...
}
```

```ts
import { createBetterAuthGuards } from "@gr8monk3ys/next-kit/auth/better-auth";
import { auth } from "@/lib/auth"; // your betterAuth({...}) instance

export const { requireUser, requireRole } = createBetterAuthGuards({
  auth,
  resolveUser: (session) => session.user,
});
```

The guards throw, they do not redirect. That suits route handlers. In a Server Component use `getUserOrNull()` and `redirect()`.

## Reference

<details>
<summary>Rate limit: checking by hand</summary>

```ts
import { createRateLimiter, rateLimitExceededResponse } from "@gr8monk3ys/next-kit/rate-limit";

const aiSearch = createRateLimiter({ limit: 10, windowMs: 60_000, prefix: "ai-search" });

export async function POST(request: Request) {
  const result = await aiSearch.checkRequest(request);
  if (!result.ok) return rateLimitExceededResponse(result);
  // ...
}
```

`check(key)` returns `{ ok, limit, remaining, resetAt, retryAfter? }`.
`retryAfter` (seconds) is present only when the request was blocked.

</details>

<details>
<summary>Rate limit: memory, Redis and Postgres stores</summary>

`MemoryStore` (the default) is a per-process counter. It does not survive a
restart and it does not coordinate across instances — acceptable as a
degraded-but-still-protective fallback, which is exactly the role it played in
every app this was lifted from.

`RedisStore` takes any client with `incr`, `pexpire`, `pttl` and `del`. That
signature is satisfied as-is by both `ioredis` and `@upstash/redis`'s REST
client:

```ts
import { Redis } from "@upstash/redis";
import { createRateLimiter, RedisStore, MemoryStore } from "@gr8monk3ys/next-kit/rate-limit";

const configured = process.env.UPSTASH_REDIS_REST_URL && process.env.UPSTASH_REDIS_REST_TOKEN;

const limiter = createRateLimiter({
  store: configured
    ? new RedisStore(Redis.fromEnv(), { prefix: "myapp:ratelimit:", onErrorLog: console.error })
    : new MemoryStore(),
  limit: 30,
  windowMs: 60_000,
});
```

`RedisStore` fails **open** by default: a Redis outage must not turn every
request into a 500. Pass `onError: "closed"` to invert that.

`PostgresStore` keeps the counters in a Postgres table, for apps that already
have a database and would otherwise run Redis only to share them between
instances. It takes a function that runs one parameterized query and returns
the rows, so any client works through a one-line adapter:

```ts
import { neon } from "@neondatabase/serverless";
import { createRateLimiter, PostgresStore } from "@gr8monk3ys/next-kit/rate-limit";

const sql = neon(process.env.DATABASE_URL!);

const limiter = createRateLimiter({
  store: new PostgresStore((text, params) => sql.query(text, params), {
    onErrorLog: console.error,
  }),
  limit: 30,
  windowMs: 60_000,
});

// pg:         (text, params) => pool.query(text, params).then((r) => r.rows)
// Prisma:     (text, params) => prisma.$queryRawUnsafe(text, ...params)
// postgres.js:(text, params) => sql.unsafe(text, params)
```

Each hit is one `INSERT … ON CONFLICT DO UPDATE`, so it is atomic without a
transaction and works over HTTP drivers. Windows are timed on the database
clock, so instances with drifting clocks still agree. It fails open by default,
like `RedisStore`, and costs one write per checked request — fine for the
traffic these apps see, and a reason to keep IP-level abuse at the edge
(Vercel Firewall, Cloudflare) on a busy one.

The table is yours to create. `postgresStoreSchema(table?)` returns the DDL:

```sql
CREATE TABLE IF NOT EXISTS rate_limits (
  key text PRIMARY KEY,
  count integer NOT NULL,
  reset_at timestamptz NOT NULL
);
CREATE INDEX IF NOT EXISTS rate_limits_reset_at_idx ON rate_limits (reset_at);
```

On Prisma or Drizzle, declare it in the schema instead, or the next migration
will treat the table as drift:

```prisma
model RateLimit {
  key     String   @id
  count   Int
  resetAt DateTime @map("reset_at") @db.Timestamptz(3)

  @@index([resetAt])
  @@map("rate_limits")
}
```

```ts
export const rateLimits = pgTable(
  "rate_limits",
  {
    key: text("key").primaryKey(),
    count: integer("count").notNull(),
    resetAt: timestamp("reset_at", { withTimezone: true }).notNull(),
  },
  (t) => [index("rate_limits_reset_at_idx").on(t.resetAt)],
);
```

The `key` column holds a SHA-256 of the bucket key, not the key itself. Raw
request-derived text can make the upsert throw (Postgres `text` rejects NUL
bytes, and the index rejects very long entries), and a store that fails open
would turn that into a way around the limit.

Rows do not expire on their own. A key's expired row is reused by its next hit,
and `hit` deletes the rest every `cleanupIntervalMs` (default 5 minutes, `0` to
turn it off and call `limiter.cleanup()` from a cron instead).

</details>

<details>
<summary>Rate limit: which headers you can trust, where</summary>

`getClientId(request)` is the default `keyFn`, and it exists because the obvious
implementation is wrong. `x-forwarded-for` is a list that proxies *append* to,
so its left-most entry is whatever the caller invented and its right-most entry
is the hop your own edge added. Reading `[0]` lets anyone mint a fresh
rate-limit bucket per request just by rotating a header.

The order is: the trusted single-value headers (below), then the **right-most**
`x-forwarded-for` entry, then an optional session cookie, then a UA fingerprint
— so that unidentified callers get their own bucket instead of sharing one
global `"anonymous"` bucket a single client could exhaust for everyone.

```ts
getClientId(request, { sessionCookieNames: ["__session"] });
getClientId(request, { platform: "cloudflare" });
getClientId(request, { trustedHeaders: ["true-client-ip"] }); // Akamai
```

#### Which headers can you trust, where

A header is only trustworthy if **your own edge overwrites it** on every
request. Nothing else does: any header your infrastructure merely passes
through is a value the caller chose.

| header | who writes it | trusted by `getClientId` |
|---|---|---|
| `x-real-ip` | your reverse proxy (nginx, Vercel, Fly, Render) | **always** |
| right-most `x-forwarded-for` | the last hop that appended — your edge | **always** |
| left-most `x-forwarded-for` | the caller | never |
| `cf-connecting-ip` | Cloudflare — **only** behind Cloudflare | only with `platform: "cloudflare"` |
| `x-vercel-forwarded-for` | Vercel — **only** on Vercel | only with `platform: "vercel"` |
| `true-client-ip`, `fastly-client-ip`, … | that CDN, on that CDN | only via `trustedHeaders` |

So the default (`platform: "generic"`) reads **no** platform header at all.
Trusting `cf-connecting-ip` off Cloudflare is a rate-limit bypass, not a
convenience: on Vercel — or on any host without Cloudflare in front — nothing
strips an inbound `cf-connecting-ip`, so a client sends a new one per request
and never shares a bucket with itself. The same is true of
`x-vercel-forwarded-for` anywhere but Vercel.

`platform` *prepends* that platform's header to the default list;
`trustedHeaders` *replaces* the list outright, for an edge this package does
not know about. Declare the platform you actually deploy on, and nothing else.

</details>

<details>
<summary>Stripe: checkout, webhooks, pinning an API version</summary>

```ts
import {
  stripe,
  getStripe,
  setDefaultStripeConfig,
  constructWebhookEvent,
  createCheckoutSession,
  createBillingPortalSession,
  isStripeConfigured,
} from "@gr8monk3ys/next-kit/stripe";

// The client is built on first property access, never at import time.
const session = await createCheckoutSession({
  customerId,
  priceId: process.env.STRIPE_PRICE_ID!,
  successUrl: "https://app.example/billing?ok=1",
  cancelUrl: "https://app.example/pricing",
  metadata: { userId },
  trialPeriodDays: 14,
});

// Webhook route: reads the RAW body itself, so the signature still verifies.
export async function POST(request: Request) {
  const event = await constructWebhookEvent(request); // uses STRIPE_WEBHOOK_SECRET
  // ...
}
```

Laziness is the point. `new Stripe(key)` at module scope throws during
`next build` on any machine without the secret, which is every CI runner. The
key is read from `STRIPE_SECRET_KEY`, falling back to `STRIPE_API_KEY`, with
wrapping quotes stripped — pasted `.env` values arrive with them often enough to
be worth handling.

### Pinning an API version

Clients are memoized on the secret key **and** the resolved config. If you pin
an `apiVersion`, set it once at module scope so the bare `stripe` proxy carries
it too:

```ts
setDefaultStripeConfig({ apiVersion: "2026-05-27.dahlia" });
```

Pass `config` to `getStripe()` only when you want a *separate* client with
different settings — each distinct config gets its own instance.

</details>

<details>
<summary>Better Auth guards</summary>

```ts
import { createBetterAuthGuards, activeOrganizationRole } from "@gr8monk3ys/next-kit/auth/better-auth";
import { auth } from "@/lib/auth"; // your betterAuth({...}) instance

export const { getUserOrNull, requireUser, requireRole, hasRole } = createBetterAuthGuards({
  auth,
  resolveUser: (session) => session.user, // or load your own row by session.user.id
});

const user = await requireUser();          // throws UnauthorizedError (401)
const admin = await requireRole("admin");  // throws ForbiddenError (403)
```

The app owns its Better Auth instance, database, schema, routes and emails; this
module only calls `auth.api.getSession` with the request headers (from
`next/headers`, loaded on first use — pass `getHeaders` to supply them
yourself). It never imports `better-auth`, and is typed structurally against
the instance. A session whose `resolveUser` returns `null` is treated as signed
out. A failing session lookup (database down) throws; it is not reported as
signed out.

Roles come from the resolved user's `role` string by default. Better Auth's
comma-separated role lists (`"member,billing"`) are split. For organization
roles, use the active organization's membership role:

```ts
createBetterAuthGuards({
  auth,
  resolveUser: (session) => session.user,
  getRole: activeOrganizationRole(auth), // no active organization -> no role
});
```

Any other `getRole(user, { session, headers })` may return one role, a list, or
`null`, synchronously or as a promise. Roles are computed only by
`hasRole` / `requireRole`.

The guards throw exactly like the Clerk ones below: map them with
`authErrorResponse` in a route handler, and use `getUserOrNull()` / `hasRole()`
plus `redirect()` in a Server Component. `UnauthorizedError`, `ForbiddenError`
and `authErrorResponse` are the same objects in both subpaths.

</details>

<details>
<summary>Clerk guards</summary>

Kept for existing consumers; new apps should use `auth/better-auth`.

```ts
import { createClerkAuth, UnauthorizedError } from "@gr8monk3ys/next-kit/auth/clerk";

export const { getUserOrNull, requireUser, requireRole, hasRole } = createClerkAuth({
  resolveUser: (clerkId) =>
    prisma.user.findUnique({
      where: { clerkId },
      select: { id: true, email: true, role: true },
    }),
});

// In a server component or route handler:
const user = await requireUser();          // throws UnauthorizedError (401)
const admin = await requireRole("admin");  // throws ForbiddenError (403)
```

The package deliberately does not talk to your database. Apps look up their own
user row by `clerkId`, against their own schema, returning their own shape — so
that lookup stays in the app as `resolveUser`, and only the Clerk plumbing lives
here. A signed-in Clerk user with no local row is treated as signed out.

`requireRole` reads a `role` string off the resolved user by default; pass
`getRole` for anything else.

**`requireUser` and `requireRole` throw — they do not redirect.** That makes
them right for route handlers and wrong for Server Components:

```ts
// Route handler: catch and map.
export async function GET() {
  try {
    return Response.json(await load(await requireUser()));
  } catch (error) {
    const response = authErrorResponse(error); // 401 / 403, or null
    if (response) return response;
    throw error;
  }
}

// Server Component: do NOT let it throw. An uncaught throw renders the error
// boundary — the visitor gets a 500, not a sign-in prompt.
const user = await getUserOrNull();
if (!user) redirect("/sign-in");
```

For an environment-gated bypass (E2E runs, a local fallback session), pass
`fallback` — it is consulted *before* Clerk and short-circuits it:

```ts
createClerkAuth({
  resolveUser,
  fallback: {
    enabled: () => process.env.E2E_LOCAL_AUTH === "true",
    resolve: () => getE2EUser(),
  },
});
```

`@clerk/nextjs` is loaded dynamically on first use, and nothing here is typed
against a specific Clerk major — v6 and v7 both work. `setClerkModule()` injects
a stand-in for tests.

`authErrorResponse(error)` turns `UnauthorizedError` / `ForbiddenError` into a
401 / 403 JSON response and returns `null` for anything else, so a catch block
can re-throw what it does not recognise.

</details>

### Fixed window, not sliding

The stores implement a **fixed window**: the first request starts a window of
`windowMs`, subsequent requests increment a counter, and the window resets once
it expires.

That is the algorithm the majority of the implementations this was extracted
from used: seven of the nine surveyed kept a `{ count, resetAt }` pair per key.
The other two kept a list of request timestamps and pruned it on every call,
which is a sliding window; both paid for it in memory proportional to the
traffic they were trying to limit.

All three stores use it, so a limiter enforces the same thing whichever backs
it — which was not true of the code this replaced.

A fixed window admits, worst case, up to `2 × limit` requests across a window
boundary. If that matters more to you than the cost, keep a sliding window
outside this package — the `RateLimitStore` interface is three methods and is
public for exactly that reason.

## Development

```bash
bun install
bun run check    # ratchet, eslint, types, import boundaries, tests, build
```

`dist/` is committed, because the tarball is a `git archive` of the repository and `require` resolves into `dist/`. Commit the rebuilt files with any change to `src/`. CI fails on a stale one.

MIT licensed. Made by [Lorenzo Scaturchio](https://lscaturchio.xyz).
