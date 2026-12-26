---
name: ruby-pro
description: Professional Ruby development: blocks and enumerables, metaprogramming with restraint, Rails conventions, and gem design. Use when writing, reviewing, or debugging Ruby code.
category: development
---

# Ruby Pro

## Overview

Ruby optimises for programmer happiness, and professional Ruby keeps that joy
while staying predictable. Blocks, enumerables, and a rich standard library
make data transformation terse; duck typing and open classes make it flexible;
Rails conventions make web apps fast to build. The discipline is in restraint:
metaprogramming only where it removes real repetition, monkey patches almost
never, and explicit boundaries where a dynamic language would otherwise let
errors surface far from their cause.

The through-line: write Ruby that reads like the problem statement, and use the
language's power to remove boilerplate, not to hide behaviour.

## When to use

- Writing or reviewing Ruby scripts, gems, or Rails applications.
- Designing a public gem API or DSL.
- Debugging performance, memory, or concurrency (threads, fibers, Ractors) issues.
- Refactoring metaprogramming-heavy or monkey-patched codebases.
- Adding types with RBS/Sorbet or tests with RSpec/Minitest.

## Core concepts

- **Enumerables over loops.** `map`, `select`, `reject`, `each_with_object`,
  `group_by`, and `sum` express intent directly. Reach for `each` only for
  side effects, and avoid mutating the collection you are iterating.
- **Blocks are the abstraction.** Yielding to a caller-supplied block replaces
  callback classes and visitor patterns. Design APIs that take blocks for
  resource management (`File.open(path) { |f| ... }` guarantees close) and
  iteration, with `&block` captured only when you must store it.
- **Duck typing with clear contracts.** Depend on what an object does
  (`respond_to?(:call)`), not its class. Keep the expected interface small and
  documented; a `Data` object (Ruby 3.2+) or keyword-argument Struct makes
  value objects immutable and self-describing.
- **Metaprogramming with restraint.** `define_method` and `method_missing` can
  build clean DSLs, but every dynamic method is invisible to grep, editors,
  and stack traces. Prefer explicit methods; when you do generate them, keep
  the generation in one obvious place and pair `method_missing` with
  `respond_to_missing?`.
- **No monkey patching application code.** Reopening core classes in an app
  creates action at a distance and upgrade landmines. Use refinements for
  scoped extensions, or plain helper modules with explicit receivers.
- **Exceptions and nil discipline.** Raise specific error classes with context;
  rescue narrowly. Treat `nil` as a value to design around (safe navigation
  `&.`, `fetch` with defaults, Null Objects) rather than sprinkling nil checks
  through business logic. Never rescue `Exception` broadly; it catches signals
  and `SystemExit` too.
- **Concurrency model awareness.** The GVL means threads help IO-bound work,
  not CPU-bound Ruby. Fibers and the async ecosystem suit many-connection
  workloads; Ractors isolate state for true parallelism with strict sharing
  rules; processes (Puma workers, Sidekiq) remain the pragmatic scaling unit.

## Practical workflow

1. **Model with plain objects first.** Small classes, keyword arguments,
   immutable value objects via `Data.define`. In Rails, keep models for
   persistence and put workflows in service objects.
2. **Write the transformation as enumerable pipelines.** Name intermediate
   results when a chain gets long; a named variable beats a clever one-liner.
3. **Design gem APIs like libraries, not scripts.** One entry point, keyword
   options with sane defaults, specific error classes, no global state, and a
   README example that actually runs.
4. **Test behaviour.** RSpec or Minitest at the public interface; factories or
   plain builders over heavy fixtures; system tests only for critical flows.
5. **Profile before optimising.** `ruby-prof`/`stackprof` and memory profiling
   find the real hot spots; frozen string literals and avoiding needless
   allocations help only where measured.
6. **Review for:** monkey patches, `method_missing` without
   `respond_to_missing?`, broad rescues, nil-check sprawl, N+1 queries in
   Rails, and callbacks hiding business logic.

Value object and pipeline sketch:

```ruby
Money = Data.define(:minor_units, :currency) do
  def initialize(minor_units:, currency:)
    raise ArgumentError, "negative amount" if minor_units.negative?
    super
  end
end

def totals_by_currency(payments)
  payments
    .select(&:approved?)
    .group_by { |payment| payment.amount.currency }
    .transform_values { |group| group.sum { |p| p.amount.minor_units } }
end
```

## Common pitfalls

- **Monkey-patch sprawl.** Core extensions in an app break on Ruby/Rails
  upgrades and confuse every new reader. Refinements or helpers instead.
- **Clever metaprogramming.** Generated methods nobody can find turn debugging
  into archaeology. Explicit code is a feature.
- **Callback-heavy Rails models.** Business logic in `before_save` chains fires
  in surprising orders and contexts. Service objects make flow visible.
- **N+1 queries.** Looping associations without `includes` is the classic Rails
  performance bug; check logs and use strict loading in development.
- **Broad rescue.** `rescue => e` is fine, `rescue Exception` is not; and a
  rescue that returns nil silently converts bugs into downstream nil errors.
- **Threading CPU work under the GVL.** Threads will not parallelise Ruby
  computation; use processes or Ractors, and measure first.
- **Mutable default arguments and shared constants.** Arrays/hashes as defaults
  or unfrozen constants get mutated across calls. Freeze constants, build
  defaults inside the method.
