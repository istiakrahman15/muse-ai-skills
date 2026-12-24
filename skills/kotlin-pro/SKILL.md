---
name: kotlin-pro
description: Build idiomatic Kotlin and Android apps: null safety, coroutines and Flow, Compose UI, and clean architecture. Use when writing, reviewing, or debugging Kotlin or Android code.
category: web-development
---

# Kotlin Pro

## Overview

Kotlin rewards modelling state explicitly: sealed classes over boolean flags,
non-null types over defensive checks, and structured concurrency over
fire-and-forget threads. Most Android pain is lifecycle and state, not syntax.

## When to use

- Writing or reviewing Kotlin for Android, backend (Ktor/Spring), or multiplatform.
- Debugging coroutine leaks, Flow collection issues, or Compose recomposition.
- Structuring modules, ViewModels, and repositories.
- Adding unit tests, Turbine Flow tests, or Compose UI tests.

## Core concepts

- **Null safety is a design tool.** Make illegal nulls unrepresentable;
  avoid `!!` outside tests and use `?.let`, Elvis, or smart casts instead.
- **Sealed state.** Model UI and domain states as `sealed interface`
  variants so `when` is exhaustive and the compiler finds every screen
  that must handle a new state.
- **Structured concurrency.** Launch work in a scope with an owner
  (`viewModelScope`, a request scope); never `GlobalScope`. Cancellation
  is cooperative: check it in long loops.
- **Flow for streams, suspend for one shot.** Expose `StateFlow` for UI
  state, collect with `collectAsStateWithLifecycle` on Android.
- **Immutability by default.** `val`, data classes, and read-only
  collections; copy to change.
- **Compose state hoisting.** Stateless composables take values and event
  lambdas; state lives in the ViewModel or a single owner.

## Practical workflow

1. Sketch states and events before screens; one `UiState` per screen.
2. Repository layer owns data sources; ViewModel owns state; UI only renders.
3. Inject dispatchers instead of hardcoding `Dispatchers.IO` so tests can
   substitute a test dispatcher.
4. Test in layers: pure unit tests for logic, Turbine for Flows,
   Compose tests for critical flows, screenshot tests for design drift.
5. Run Detekt/ktlint in CI and treat warnings as errors in release builds.

## Common pitfalls

- Collecting a Flow in `LaunchedEffect` without lifecycle awareness,
  leaking work while the screen is backgrounded.
- Catching `CancellationException` and swallowing it, breaking cancellation.
- Mutable state exposed as `MutableStateFlow` publicly; expose `StateFlow`.
- Heavy work in composition or in `init` blocks instead of effects.
- `!!` on platform types from Java APIs without a null check.

## Checklist

- [ ] No `!!` or `GlobalScope` in production code
- [ ] UI state is one sealed/immutable model per screen
- [ ] Flows collected lifecycle-aware; dispatchers injected
- [ ] CancellationException rethrown, never swallowed
- [ ] Unit + Flow tests pass; lint clean
