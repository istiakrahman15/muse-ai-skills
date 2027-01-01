---
name: deno-pro
description: Professional Deno development: permissions model, deno.json tasks and imports, npm and JSR dependencies, Deno Deploy, testing, and migrating Node.js code safely. Use when building, reviewing, or debugging Deno applications.
category: backend-and-apis
---

# Deno Pro

## Overview

Deno is a secure-by-default JavaScript and TypeScript runtime from the
creator of Node.js. TypeScript, JSX, a formatter, a linter, a test
runner, and a bundler ship in one binary, and web-standard APIs
(`fetch`, `Request`, `Response`, Web Streams, Web Crypto) are the
native surface rather than an afterthought. The defining difference
from Node is permissions: a Deno program can do nothing with the
filesystem, network, environment, or subprocesses until you grant it,
which makes the blast radius of a dependency or a script explicit.

## When to use

- Small services, CLIs, and scripts where explicit permissions and
  zero-config TypeScript matter.
- Edge or serverless work targeting Deno Deploy.
- Running untrusted or third-party code with a tight permission set.
- Modernising a Node project that mostly uses web-standard APIs.

## Core concepts

- Permissions: `--allow-net`, `--allow-read`, `--allow-write`,
  `--allow-env`, `--allow-run`, `--allow-ffi`, `--allow-sys`. Scope
  them (`--allow-net=api.example.com`, `--allow-read=./data`) instead
  of granting blanket access, and never ship `--allow-all` to
  production just to silence a prompt. `Deno.permissions.query` lets
  code check before it acts.
- Configuration: `deno.json` (or `deno.jsonc`) holds tasks, import
  maps, compiler options, lint and format rules, and workspace
  members. `deno task <name>` is the script runner; keep the real
  permission flags in the task definition so they are reviewed in
  version control, not typed from memory.
- Imports: URL imports, `jsr:` packages (the JSR registry, built for
  TypeScript), and `npm:` specifiers for the npm ecosystem.
  `deno.lock` pins the full graph; commit it and use `--frozen` in CI.
  Prefer JSR or web-standard libraries over `npm:` when both exist,
  since npm packages may assume Node internals.
- Node compatibility: `node:` specifiers and a growing compatibility
  layer run most Node code, and `package.json` with `node_modules`
  works when a project needs it. Compatibility is broad, not total:
  native addons, some `worker_threads` behaviour, and packages that
  spawn `node` can still fail, so test on Deno itself.
- Standard library: `@std/*` on JSR covers path handling, assertions,
  collections, encoding, HTTP helpers, and more, versioned per module.
  Reach for it before adding a random npm utility.
- HTTP: `Deno.serve` takes a standard `fetch`-style handler and is
  fast; frameworks like Hono and Fresh build on the same
  Request/Response model, which keeps handlers portable to other
  runtimes and to Deno Deploy.
- Testing and tooling: `deno test` with `@std/assert`, `deno fmt`,
  `deno lint`, `deno check` for type checking, `deno compile` for a
  single-binary executable, and `deno bench` for benchmarks. Run all
  of them in CI; they are fast enough that skipping them saves
  nothing.

## Workflow

1. Pin the Deno version in CI and in `deno.json` tasks; Deno moves
   quickly and permission or API changes land in minor releases.
2. Write the narrowest permission set that works, scope each grant,
   and record it in the task definition.
3. Add dependencies through JSR or `npm:` specifiers, commit
   `deno.lock`, and verify a clean checkout with `--frozen`.
4. Type-check with `deno check`, lint, format, and run `deno test`
   with only the permissions the tests genuinely need.
5. For deployment, confirm the target (Deno Deploy, a container, a
   compiled binary) runs the same permission set you tested with;
   Deploy ignores local flags, so code must not depend on filesystem
   writes it will not get there.

## Common pitfalls

- Reaching for `--allow-all` during development and shipping it;
  the permission model only protects you if the grants stay narrow.
- Assuming every npm package works: test native dependencies and
  framework internals early, before committing a team to the switch.
- Forgetting `deno.lock` in version control, so CI resolves a
  different dependency graph than your machine did.
- Using Node-style `process.env` and `__dirname` habits instead of
  `Deno.env` and `import.meta.url`; both work in compat mode, but
  the native forms are clearer about what permission they need.
- Treating Deno Deploy like a long-lived server: no persistent local
  disk, request-scoped execution, and KV or an external database for
  state.

## Quality checklist

- Permission grants scoped and recorded in `deno.json` tasks, no
  blanket `--allow-all` in production.
- `deno.lock` committed; CI installs frozen and runs check, lint,
  fmt, and tests.
- Dependencies prefer JSR and web standards; npm packages verified
  running on Deno, not assumed.
- Secrets come from the environment with `--allow-env` scoped to the
  exact variable names where practical.
- Graceful shutdown and timeouts handled for servers, same as any
  production runtime.
