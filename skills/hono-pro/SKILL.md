---
name: hono-pro
description: "Build fast edge-ready APIs with Hono: routing, middleware, validation, RPC client, and deployment to Cloudflare Workers, Bun, Deno, or Node. Use when building or reviewing a Hono app."
category: web-development
---

# Hono Pro

A practical guide to Hono, the small web framework built on Web Standards (Request/Response) that runs unchanged on Cloudflare Workers, Bun, Deno, and Node.js.

## Overview

Hono's core idea: write handlers against the standard `Request`/`Response` APIs with a tiny router (RegExpRouter) that is faster than most Node frameworks, then deploy the same code to any runtime with a one-line adapter. TypeScript inference flows from route definitions to the RPC client, so the frontend gets end-to-end types without codegen.

## When to use

- APIs on Cloudflare Workers or other edge runtimes.
- Bun/Deno/Node services where Express feels heavy and types matter.
- Full-stack apps wanting tRPC-style typed clients without extra tooling.

## Core concepts

- **Context (`c`).** `c.req` (params, query, headers, body), `c.json()`, `c.text()`, `c.html()`, `c.header()`, `c.status()`, `c.set()`/`c.get()` for per-request variables typed via `Variables`.
- **Routing.** `app.get('/users/:id', ...)`, regex params (`:id{[0-9]+}`), optional params, wildcards, `app.route('/api', subApp)` for composing modules, `app.basePath()`.
- **Middleware.** `app.use('*', logger())`, built-ins: `cors`, `etag`, `compress`, `secureHeaders`, `jwt`, `basicAuth`, `bearerAuth`, `timeout`, `bodyLimit`. Custom middleware is `async (c, next) => { ...; await next(); }`.
- **Validation.** `@hono/zod-validator` with Zod schemas on `json`/`query`/`param`/`form`; invalid input returns 400 before the handler runs and the handler reads typed data via `c.req.valid('json')`.
- **RPC client.** Export `type AppType = typeof app`, then `hc<AppType>(url)` gives a typed client mirroring every route.
- **Errors.** `app.onError((err, c) => ...)`, `app.notFound(...)`, throw `HTTPException` for status-coded errors.

## Practical workflow

**1. Scaffold.**
```bash
npm create hono@latest my-app
```

**2. Typed app with variables and validation.**
```ts
import { Hono } from 'hono';
import { zValidator } from '@hono/zod-validator';
import { z } from 'zod';

type Env = { Variables: { userId: string } };
const app = new Hono<Env>();

app.use('/api/*', async (c, next) => {
  const token = c.req.header('Authorization');
  if (!token) return c.json({ error: 'unauthorized' }, 401);
  c.set('userId', await verify(token));
  await next();
});

const schema = z.object({ title: z.string().min(1) });
app.post('/api/posts', zValidator('json', schema), (c) => {
  const { title } = c.req.valid('json');
  return c.json({ title, author: c.get('userId') }, 201);
});

export default app;
```

**3. Deploy.** Cloudflare: `export default app` with Wrangler. Bun: `export default { port: 3000, fetch: app.fetch }`. Node: `serve({ fetch: app.fetch, port: 3000 })` from `@hono/node-server`.

**4. Test without a server.** `const res = await app.request('/api/posts', { method: 'POST', body: ... })` — no port, no supertest.

## Pitfalls

- Middleware order matters: register auth before the routes it protects; `app.use` after routes does not apply to them.
- Returning nothing from a handler sends an empty 200; always return a `c.*` response.
- On Workers there is no filesystem or Node APIs unless `nodejs_compat` is enabled; keep handlers Web-Standard.
- Env bindings differ per runtime: use `c.env` (typed via `Bindings`) instead of `process.env` on edge.
- RPC types break if routes are defined in a loop or the app type is not exported as a single chained expression; chain `.get().post()` when inference is lost.

## Checklist

- [ ] Routes grouped with `app.route()` per resource
- [ ] Every input validated (zod-validator) before handler logic
- [ ] Auth middleware scoped to protected prefixes only
- [ ] `onError`/`notFound` return consistent JSON shape
- [ ] Secrets read from `c.env`, never hardcoded
- [ ] Tests use `app.request()` for handler-level coverage
