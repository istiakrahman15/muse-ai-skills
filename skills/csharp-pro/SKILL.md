---
name: csharp-pro
description: Professional C# and .NET development: nullable reference types, async/await discipline, records, LINQ, and ASP.NET Core services. Use when writing, reviewing, or debugging C# code.
category: development
---

# C# Pro

## Overview

Modern C# is a sharp, expressive language on a fast cross-platform runtime.
Records, pattern matching, nullable reference types, top-level statements, and
source generators remove most of the ceremony older C# was known for.
Professional C# means turning nullability on and meaning it, treating
async/await as a contract rather than a keyword sprinkle, modelling data with
immutable records, and keeping ASP.NET Core services thin at the edges with the
real logic in plain, testable classes.

The through-line: make the compiler prove what it can, and keep the runtime
behaviour (threads, allocations, disposal) explicit where it matters.

## When to use

- Writing or reviewing C# services, APIs, libraries, or desktop/Unity-adjacent code.
- Building ASP.NET Core minimal APIs or MVC controllers.
- Debugging async deadlocks, thread-pool starvation, or memory pressure.
- Designing domain models with records, discriminated-union-style hierarchies, and generics.
- Migrating .NET Framework code to modern .NET.

## Core concepts

- **Nullable reference types on.** `<Nullable>enable</Nullable>` turns null from
  a runtime surprise into a compile-time conversation. Annotate honestly; a
  `!` null-forgiving operator is a claim you must be able to defend in review.
- **Records for data, classes for behaviour.** Positional records give value
  equality and `with` expressions for immutable updates. Use `record struct`
  for small hot values, and plain classes where identity and mutation are the
  point.
- **Async all the way.** Async methods return `Task`/`Task<T>` (or `ValueTask`
  only where allocation truly matters), accept a `CancellationToken`, and are
  awaited by callers. Never block on `.Result` or `.Wait()`; that is how
  deadlocks and thread-pool starvation start. `ConfigureAwait(false)` belongs
  in library code, not application code.
- **LINQ with awareness.** LINQ reads beautifully for in-memory transforms, but
  deferred execution means a query is a recipe, not a result: materialise once
  (`ToList()`) when you iterate twice, and know when EF Core translates your
  LINQ to SQL versus silently evaluating on the client.
- **Pattern matching over type checks.** `switch` expressions with property and
  relational patterns replace chains of `is` casts and nested ifs, and the
  compiler warns when a case is missing.
- **Disposal is part of the design.** `using` declarations for anything
  `IDisposable`, `IAsyncDisposable` where cleanup itself awaits, and dependency
  injection lifetimes (singleton/scoped/transient) chosen deliberately: a scoped
  service captured by a singleton is a bug that compiles.
- **Span and allocation discipline where hot.** `Span<T>`, `ArrayPool<T>`, and
  `stackalloc` exist for measured hot paths. Everywhere else, readable code
  wins; profile before optimising.

## Practical workflow

1. **Model the domain in types.** Records for values and DTOs, enums or sealed
   record hierarchies for states, non-nullable by default.
2. **Write async boundaries first.** Decide which operations do IO, thread
   `CancellationToken` through, and keep CPU work off request threads unless
   it is genuinely parallelisable.
3. **Keep endpoints thin.** Minimal API or controller: bind, validate, call a
   service, map the result. Business rules live in classes you can unit test
   without a web host.
4. **Handle failure explicitly.** Result types or exceptions with intent;
   translate infrastructure errors at boundaries; log once with structured
   properties, not string interpolation.
5. **Test at the right level.** xUnit/NUnit for logic with fakes at seams,
   `WebApplicationFactory` for integration, Testcontainers for real databases.
6. **Review for:** `.Result`/`.Wait()`, `async void` outside event handlers,
   missing cancellation, captive dependencies, EF queries that materialise
   whole tables, and `!` operators without justification.

Service sketch:

```csharp
public sealed record OrderSummary(int Id, decimal Total, string Status);

public sealed class OrderService(IOrderRepository orders)
{
    public async Task<OrderSummary?> GetSummaryAsync(
        int id, CancellationToken cancellationToken)
    {
        var order = await orders.FindAsync(id, cancellationToken);
        return order is null
            ? null
            : new OrderSummary(order.Id, order.Total, order.Status.ToString());
    }
}
```

## Common pitfalls

- **Sync-over-async.** Blocking on tasks deadlocks under synchronization
  contexts and starves the thread pool under load. If it awaits, callers await.
- **async void.** Exceptions vanish into the process. Reserve it for UI event
  handlers; everything else returns `Task`.
- **Ignoring cancellation.** A request the client abandoned should stop costing
  database and CPU time. Pass the token to every IO call.
- **LINQ surprises.** Multiple enumeration re-runs queries; `Count()` on an
  `IEnumerable` walks it; EF client evaluation pulls tables into memory.
- **Captive dependencies.** Singleton holding a scoped `DbContext` shares one
  context across requests. Match lifetimes or inject a factory/scope.
- **Null-forgiving spray.** Each `!` disables the safety you enabled. Fix the
  model or check properly instead.
- **Premature micro-optimisation.** Span gymnastics in cold code cost clarity
  and buy nothing. Measure, then optimise the proven hot spot.
