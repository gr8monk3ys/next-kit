---
name: verify
description: Builds next-kit and drives the built rate limiter through its CommonJS entry point to confirm the third request in a window of two gets a 429.
---

# Verify next-kit

A library with no server, so running it means building it and calling the built
output the way a consumer's `require` resolves it.

Install and build:

```sh
bun install --frozen-lockfile
bun run build
```

Call the built rate limiter (limit 2, three requests from one client):

```sh
node -e '
const { withRateLimit } = require("./dist/rate-limit/index.js");
const GET = withRateLimit(async () => Response.json({ ok: true }), { limit: 2, windowMs: 60000, prefix: "verify" });
(async () => {
  for (let i = 0; i < 3; i++) {
    const r = await GET(new Request("http://localhost/", { headers: { "x-forwarded-for": "203.0.113.7" } }));
    console.log(r.status, r.headers.get("x-ratelimit-remaining"), r.headers.get("retry-after"));
  }
})();
'
```

Expected: two `200` lines, then a `429` line whose last field is the seconds
left in the window (60 or just under).

`bun run build` rewrites the committed `dist/`. Finish with
`git diff --exit-code -- dist`: no output means `dist/` matches `src/`; a diff
means commit the rebuilt `dist/` with the `src/` change.
