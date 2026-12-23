---
name: rust-pro
description: Write idiomatic Rust: ownership and borrowing, error handling with Result, Cargo workspaces, async with Tokio, and testing. Use when writing, reviewing, or debugging Rust code, CLIs, or services.
category: backend-and-apis
---

# Rust Pro

## Overview

Rust rewards designs that make invalid states unrepresentable: enums over
booleans, newtypes over raw strings, and `Result` over exceptions. Most
beginner pain is the borrow checker rejecting a design that shares mutable
state too freely; the fix is usually restructuring ownership, not reaching
for `clone()` or `unsafe`.

## When to use

- Writing or reviewing Rust services, CLIs, libraries, or WebAssembly.
- Untangling borrow-checker, lifetime, or trait-bound errors.
- Structuring a Cargo workspace, features, and release profiles.
- Adding async I/O with Tokio or tests with cargo test / proptest.

## Core concepts

- **Ownership first.** Prefer owned values and moves; borrow (`&T`, `&mut T`)
  for temporary access. Clone only when the copy is semantically needed.
- **Errors as values.** Return `Result<T, E>`; use `?` to propagate, add
  context at boundaries, and reserve `unwrap()` for tests and invariants
  you can state in one sentence. `thiserror` for libraries, `anyhow` for apps.
- **Enums and pattern matching.** Model states as enum variants and match
  exhaustively; the compiler then finds every place a new variant matters.
- **Traits over inheritance.** Small traits, generic bounds where performance
  matters, `dyn Trait` where flexibility matters. Derive `Debug`, `Clone`,
  `PartialEq` deliberately, not by reflex.
- **Iterators over index loops.** `iter().filter().map().collect()` states
  intent and avoids bounds checks; reach for loops when control flow is clearer.
- **Async is not threads.** Tokio tasks are cheap but must not block: no
  synchronous file/network I/O or long CPU work inside async fns; use
   `spawn_blocking` for CPU-heavy or blocking calls.
- **Unsafe is a contract.** Every `unsafe` block needs a `// SAFETY:` comment
  naming the invariant the caller/compiler cannot check. Prefer safe crates
  (`bytemuck`, `zerocopy`) before hand-rolled pointer code.

## Practical workflow

1. Sketch types before functions: what are the states, who owns what, which
   errors can occur. Let the compiler check the design.
2. `cargo new` / workspace layout: library crate for logic, thin binary crate
   for CLI/HTTP wiring, so tests exercise the library directly.
3. Pin the toolchain with `rust-toolchain.toml`; format with `cargo fmt`,
   lint with `cargo clippy -- -D warnings` in CI.
4. Test in layers: unit tests beside the code, integration tests in `tests/`,
   doc-tests for public examples, property tests for parsers/serializers.
5. Profile before optimizing: `cargo build --release`, then `perf`/`samply`
   or criterion benchmarks. Check allocations and clone counts first.

## Common pitfalls

- Fighting the borrow checker with `Rc<RefCell<T>>` everywhere instead of
  restructuring ownership; shared mutable state is a design smell in Rust too.
- `unwrap()`/`expect()` on user input, network, or file data in production.
- Holding a `MutexGuard` across an `.await` point (deadlocks, `Send` errors).
- Over-generic APIs that leak implementation types into public signatures.
- Ignoring `#[must_use]` warnings on `Result` — silently dropped errors.

## Checklist

- [ ] `cargo fmt --check` and `cargo clippy -- -D warnings` pass
- [ ] No `unwrap()` outside tests/invariants; errors carry context
- [ ] Public API documented with examples that compile as doc-tests
- [ ] Async code never blocks the runtime; locks not held across `.await`
- [ ] Every `unsafe` block has a SAFETY comment
