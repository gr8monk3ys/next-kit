# Top features

What a consuming app must be able to do, each with the check to run against the built `dist/`
(`bun install --frozen-lockfile && bun run build` first). No server, secrets or real database.

| Feature | Check | Expect |
|---|---|---|
| Rate limit a route | the three-request script in the `verify` skill | `200`, `200`, then `429` with the seconds left |
| Share limits across instances in Postgres | `bunx vitest run src/__tests__/postgres-store.test.ts` (in-memory PGlite) | all tests pass, the two real-server ones skipped |
| Verify a Stripe webhook | `bunx vitest run src/__tests__/stripe.test.ts -t constructWebhookEvent` | the signature tests pass |
| Guard a route with Better Auth | the signed-out script below | `401` |
| Guard a route with Clerk | `bunx vitest run src/__tests__/auth-clerk.test.ts` | all tests pass |

Signed out, through the built Better Auth guard:

```sh
node -e '
const { createBetterAuthGuards, authErrorResponse } = require("./dist/auth/better-auth.js");
const g = createBetterAuthGuards({ auth: { api: { getSession: async () => null } }, resolveUser: (s) => s.user, getHeaders: async () => new Headers() });
g.requireUser().catch((e) => console.log(authErrorResponse(e).status));'
```
