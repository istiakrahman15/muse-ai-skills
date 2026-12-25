---
name: swift-pro
description: Professional Swift and SwiftUI development: value semantics, concurrency, protocol-oriented design, and Apple platform apps. Use when writing, reviewing, or debugging Swift code.
category: development
---

# Swift Pro

## Overview

Swift rewards **value semantics, strong types, and structured concurrency**. Professional
Swift means modelling state so invalid states cannot compile, preferring structs and enums
over class hierarchies, treating optionals as a design signal rather than a nuisance, and
letting the compiler's concurrency checks (Sendable, actors, main-actor isolation) catch
data races before users do. SwiftUI is a function of state: describe the UI for every state
and let the framework diff, instead of imperatively mutating views.

The through-line: make the type system do the work — if it compiles, whole classes of bugs
are already gone.

## When to use

- Writing or reviewing Swift for iOS, macOS, watchOS, or server-side Swift.
- Building SwiftUI interfaces and managing their state.
- Debugging concurrency warnings, actor isolation, or Sendable errors.
- Designing APIs with protocols, generics, and result builders.
- Migrating completion-handler code to async/await.

## Core concepts

- **Value types first.** Structs and enums copy; classes share. Default to structs, reach
  for a class (or actor) only when identity or shared mutable state is the point. Enums
  with associated values model state machines (`loading`, `loaded(Data)`, `failed(Error)`)
  far better than boolean flag soup.
- **Optionals are information.** `guard let` for early exit, `if let` for scoped use,
  `??` for defaults, optional chaining for propagation. Force-unwrapping (`!`) is a crash
  you scheduled; reserve it for provably-safe cases and say why in a comment.
- **Protocol-oriented design.** Small protocols with default implementations in extensions,
  composed as needed, beat deep inheritance. Use `some Protocol` (opaque types) for
  return values and generics with constraints for reusable algorithms; avoid `any` unless
  you truly need existential erasure and accept its performance cost.
- **Structured concurrency.** `async`/`await` for sequential async work, `TaskGroup` for
  parallel fan-out with cancellation, actors to protect shared mutable state, and
  `@MainActor` for anything touching UI. Never block a thread with semaphores to fake
  sync; propagate cancellation (`Task.isCancelled`, `try Task.checkCancellation()`).
- **SwiftUI state ownership.** `@State` for view-local value state, `@Binding` to pass
  write access down, `@Observable` classes for shared model state, `@Environment` for
  app-wide dependencies. One source of truth per piece of state; derived values are
  computed, not stored and synced by hand.
- **Error handling with typed throws.** `throws` for recoverable failures, `Result` when
  errors are values to store or pass, `try?` only when nil genuinely means "no value".
  Map errors at layer boundaries so UI sees user-meaningful cases, not raw `URLError`s.

## Practical workflow

1. **Model the domain in types.** Enums for states, structs for data, protocols for
   capabilities. If a state combination is impossible, make it unrepresentable.
2. **Write the happy path with guard.** Validate preconditions early and exit; keep the
   main flow at one indentation level.
3. **Isolate concurrency.** Decide which actor owns each piece of mutable state before
   writing the code; annotate UI-facing types `@MainActor` and let the compiler check you.
4. **Build UI as state functions.** For every model state, a view; use previews with
   representative states (empty, loading, loaded, error) as living documentation.
5. **Test the model, preview the view.** Unit-test business logic and state transitions
   (Swift Testing or XCTest); snapshot or preview-test layout. Keep logic out of view
   bodies so it is testable without rendering.
6. **Review for:** force unwraps, retain cycles in closures (`[weak self]` where needed),
   `@State` used for shared state, unstructured `Task {}` that swallows cancellation,
   and main-thread blocking work.

State modelling sketch:

```swift
enum LoadState<Value> {
    case idle
    case loading
    case loaded(Value)
    case failed(String)
}

@MainActor
@Observable
final class ProfileModel {
    private(set) var state: LoadState<Profile> = .idle
    private let service: ProfileService

    init(service: ProfileService) { self.service = service }

    func load(id: String) async {
        state = .loading
        do {
            state = .loaded(try await service.fetchProfile(id: id))
        } catch is CancellationError {
            state = .idle
        } catch {
            state = .failed("Could not load profile. Try again.")
        }
    }
}
```

## Common pitfalls

- **Class-everything design.** Shared mutable reference types passed everywhere create
  action-at-a-distance bugs. Value types plus one observable owner is calmer.
- **Force-unwrap and force-try habits.** `try!` and `as!` crash in production on the one
  input you did not test. Handle the failure or prove it impossible.
- **Fighting the concurrency checker.** `@unchecked Sendable` and `nonisolated(unsafe)`
  silence warnings by opting out of safety; restructure ownership instead.
- **State duplication in SwiftUI.** Copying model data into `@State` and syncing with
  `onChange` drifts. Bind directly to the source of truth.
- **Retain cycles.** Closures stored on `self` that capture `self` strongly leak the whole
  object graph; capture lists (`[weak self]`) and `guard let self` break the cycle.
- **Massive view bodies.** A 300-line `body` is untestable and slow to type-check; extract
  subviews and move logic into the model.
- **Ignoring cancellation.** Long tasks that never check cancellation waste battery and
  can write stale results over fresh state; check after every `await`.
