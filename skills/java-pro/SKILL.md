---
name: java-pro
description: Professional Java development: records, sealed types, virtual threads, streams, and JVM service design. Use when writing, reviewing, or debugging Java code.
category: development
---

# Java Pro

## Overview

Modern Java is not the verbose Java of 2010. Records, sealed interfaces, pattern
matching, text blocks, and virtual threads let you write compact, type-safe code
that still runs on the JVM's mature runtime, garbage collectors, and tooling.
Professional Java means modelling the domain with immutable types, keeping
exceptions for genuinely exceptional paths, treating null as a design failure at
API boundaries, and knowing which thread model your workload actually needs
instead of reaching for a thread pool by habit.

The through-line: let the type system and the runtime do the work, and keep
business logic plain, testable, and framework-light.

## When to use

- Writing or reviewing Java services, libraries, or Android-adjacent JVM code.
- Migrating older Java (8/11) code to modern idioms (17/21+).
- Debugging concurrency, memory, or GC behaviour in a JVM process.
- Designing APIs with records, sealed types, and generics.
- Choosing between platform threads, virtual threads, and reactive stacks.

## Core concepts

- **Records for data.** A `record` gives immutability, `equals`, `hashCode`, and
  `toString` for free. Use records for DTOs, value objects, and events; add a
  compact constructor to validate invariants so an invalid instance cannot exist.
- **Sealed types for closed sets.** `sealed interface Result permits Ok, Err`
  plus pattern-matching `switch` makes the compiler enforce exhaustive handling.
  Prefer this over enum-plus-nullable-fields or class hierarchies with casts.
- **Optional at boundaries only.** Return `Optional<T>` from lookup methods that
  may legitimately find nothing; never use it as a field, parameter, or inside
  collections. Inside the domain, prefer non-null types and fail fast.
- **Streams with restraint.** Streams shine for map/filter/collect pipelines over
  collections. A plain loop beats a nested stream with side effects. Collect to
  unmodifiable lists (`toList()`), and never mutate shared state from a parallel
  stream.
- **Virtual threads for blocking IO.** Virtual threads (Java 21+) make
  thread-per-request cheap again: write straightforward blocking code and let the
  runtime park carriers instead of building callback or reactive plumbing. Watch
  for pinning: long `synchronized` blocks and native calls can pin a carrier.
- **Exceptions with intent.** Checked exceptions for recoverable conditions the
  caller must handle, unchecked for programming errors. Wrap low-level exceptions
  at layer boundaries with context; never catch `Exception` and swallow it, and
  never use exceptions for ordinary control flow.
- **Dependency injection without magic.** Constructor injection, interfaces at
  real seams (persistence, external services), and plain objects for the rest.
  If a class needs a framework to be unit-testable, the design is the problem.

## Practical workflow

1. **Model the domain first.** Records for values, sealed interfaces for states
   and outcomes, enums for fixed sets. Make illegal states unrepresentable.
2. **Write the happy path plainly.** Guard clauses, early returns, small methods
   with one job. Reach for streams only where they read better than a loop.
3. **Decide the thread model explicitly.** CPU-bound work: a bounded platform
   pool sized to cores. IO-bound request handling: virtual threads. Shared
   mutable state: confine it, make it immutable, or guard it deliberately.
4. **Handle failure at boundaries.** Translate persistence and network errors
   into domain outcomes; log once, with context, where the failure is handled.
5. **Test behaviour, not implementation.** JUnit 5 with plain fakes for seams;
   Testcontainers when a real database matters. Keep tests fast enough to run
   on every commit.
6. **Review for:** nulls leaking across APIs, mutable DTOs, swallowed exceptions,
   `synchronized` around IO, unbounded thread pools, and equals/hashCode
   overridden by hand where a record would do.

Domain modelling sketch:

```java
public sealed interface PaymentResult
        permits PaymentResult.Approved, PaymentResult.Declined {
    record Approved(String transactionId, Money amount) implements PaymentResult {}
    record Declined(String reason) implements PaymentResult {}
}

public record Money(long minorUnits, Currency currency) {
    public Money {
        if (minorUnits < 0) throw new IllegalArgumentException("negative amount");
        Objects.requireNonNull(currency);
    }
}

String describe(PaymentResult result) {
    return switch (result) {
        case PaymentResult.Approved a -> "Approved " + a.transactionId();
        case PaymentResult.Declined d -> "Declined: " + d.reason();
    };
}
```

## Common pitfalls

- **Getter/setter JavaBeans everywhere.** Mutable bags of fields push invariants
  into every caller. Records plus validation in the compact constructor fix it.
- **Null as a return value.** Callers forget to check. Return `Optional`, an
  empty collection, or a sealed result type instead.
- **Thread-pool cargo culting.** Huge fixed pools for blocking IO waste memory
  and hide backpressure. Virtual threads plus a semaphore for the real limit
  (for example database connections) is usually the honest design.
- **Catching broad exceptions.** `catch (Exception e) {}` hides bugs and breaks
  interrupt handling. Catch narrowly, restore the interrupt flag, add context.
- **Hand-rolled equals/hashCode.** Easy to get subtly wrong with inheritance;
  records and final classes with value semantics avoid the trap.
- **Framework-first design.** Annotating everything before the domain works
  makes code hard to test and harder to move. Plain Java first, framework at
  the edges.
- **Ignoring GC and heap signals.** Repeated full GCs or rising old-gen usage
  are design feedback (caches without bounds, retained collections), not just
  tuning knobs.
