---
name: bun-pro
description: Professional Bun development: runtime APIs, package manager, bundler, test runner, workspaces, and migrating Node.js projects to Bun safely. Use when building, reviewing, or debugging Bun applications.
category: web-development
---

# Bun Pro

## Overview

Bun is an all-in-one JavaScript and TypeScript toolkit: a fast runtime,
package manager, bundler, and test runner in one binary. It runs
TypeScript and JSX directly, installs packages quickly with a binary
lockfile, and ships native APIs for HTTP servers, files, hashing,
SQLite, and shell scripting. The wins are real, but compatibility is
not total: Node.js APIs are mostly implemented, native addons and some
framework internals can still break, and production behaviour must be
tested on Bun itself, not assumed from Node.

## When to use

- Starting a new TypeScript service, CLI, or script where fast startup
  and built-in tooling matter.
- Speeding up installs and CI in an existing npm, yarn, or pnpm repo.
- Replacing a pile of small tools (ts-node, nodemon, jest for unit
  tests, a bundler for simple builds) with one binary.
- Debugging differences between Bun and Node behaviour in a project
  that runs on both.

## Core concepts

- Runtime: `bun run file.ts` executes TypeScript and JSX with no build
  step. It implements most Node APIs (`node:fs`, `node:http`, and
  friends) plus web standards like `fetch`, `Request`, and `Response`.
  Prefer the web-standard APIs in new code; they port anywhere.
- Package manager: `bun install` reads `package.json`, writes
  `bun.lock` (text in newer versions), and caches packages globally.
  `bun add`, `bun remove`, and `bun update` mirror npm habits. Commit
  the lockfile and use `bun install --frozen-lockfile` in CI so builds
  are reproducible.
- Workspaces: Bun supports workspaces in `package.json` like npm.
  Filtered scripts and hoisting behaviour differ from pnpm, so test
  monorepo installs from a clean checkout before switching a team.
- Bundler: `Bun.build` and `bun build` bundle for browser, Bun, or
  Node targets with tree shaking and minification. It is a bundler,
  not a full app framework: for React apps with SSR and routing, use
  the framework's own build and let Bun be the runtime and installer.
- Test runner: `bun test` is Jest-compatible for common matchers,
  mocks, and snapshots, and runs TypeScript directly. Watch mode and
  coverage exist; advanced Jest features may not, so check before
  migrating a large suite wholesale.
- Native APIs: `Bun.serve` for HTTP and WebSockets, `Bun.file` and
  `Bun.write` for files, `Bun.password` for hashing, `bun:sqlite` for
  embedded SQLite, and `Bun.$` for shell commands in scripts. These
  are fast and pleasant, but they tie code to Bun; wrap them behind a
  small module if portability matters.
- Environment: Bun loads `.env` files automatically and exposes
  `Bun.env` / `process.env`. Automatic loading is convenient locally
  and surprising in production if a stray `.env` ships; be explicit
  about which file loads where.
- Compatibility gaps: some Node internals, `worker_threads` edge
  cases, native `.node` addons, and packages that shell out to `node`
  can fail. `bunx` runs package binaries; scripts with a
  `#!/usr/bin/env node` shebang still need Node unless rewritten.

## Workflow

1. Pin the Bun version (`packageManager` field or CI setup action) so
   every machine and runner uses the same release; Bun moves fast and
   behaviour changes between versions.
2. Install with `bun install`, commit the lockfile, and confirm a
   clean clone plus `--frozen-lockfile` reproduces the tree.
3. Run the app and the test suite on Bun itself. Green on Node proves
   nothing about Bun-specific paths.
4. For servers, use `Bun.serve` with explicit routes or a framework
   handler, set timeouts, and handle graceful shutdown on SIGTERM.
5. Build with `bun build` only for the targets it suits (CLIs, simple
   bundles, compiled executables with `--compile`); keep framework
   builds for framework apps.
6. In Docker, use the official `oven/bun` image, copy the lockfile
   first for layer caching, install with `--frozen-lockfile
   --production`, and run as a non-root user.

## Common pitfalls

- Assuming full Node compatibility: test native dependencies and
  framework internals early, before committing a team to the switch.
- Forgetting `--frozen-lockfile` in CI, so installs drift from the
  committed lockfile.
- Relying on automatic `.env` loading in production images.
- Using `Bun.$` with unsanitised user input; shell interpolation is
  injection if values are not escaped by the API's own handling.
- Mixing lockfiles: once Bun is the package manager, delete
  `package-lock.json` / `yarn.lock` / `pnpm-lock.yaml` so nobody
  installs a different tree.
- Compiling executables and expecting dynamic imports or native addons
  to resolve the same way as in development.

## Quality checklist

- Bun version pinned everywhere; lockfile committed; CI uses frozen
  installs.
- App and tests verified running on Bun, not just Node.
- Native or Node-specific dependencies checked against Bun
  compatibility.
- Secrets come from the environment, never from a committed `.env`.
- Server has timeouts, error handling, and graceful shutdown.
