---
name: angular-pro
description: Professional Angular development: standalone components, signals, RxJS discipline, routing, forms, and performance. Use when writing, reviewing, or debugging Angular applications.
category: web-development
---

# Angular Pro

## Overview

Modern Angular rewards small, standalone components with explicit
inputs and outputs, signals for local state, and RxJS reserved for
genuinely asynchronous streams. Professional Angular is mostly
discipline: no subscription leaks, change detection that stays cheap,
and a router and form setup that scale past the first screen.

## When to use

- Building or reviewing an Angular app, feature, or component library.
- Debugging change-detection loops, memory leaks, or slow rendering.
- Designing routing, guards, interceptors, or reactive forms.
- Migrating from NgModules or older patterns to standalone/signals.

## Core concepts

- Standalone components are the default: import exactly what a
  component uses, lazy-load routes with `loadComponent`/`loadChildren`,
  and keep shared UI in a small library, not a god module.
- Signals (`signal`, `computed`, `effect`) hold synchronous state;
  RxJS holds streams over time (HTTP, websockets, user input).
  `toSignal`/`toObservable` bridge them deliberately, not everywhere.
- `OnPush` change detection plus immutable inputs keeps rendering
  predictable; mutating an input object in place breaks it silently.
- Every subscription needs an owner: `takeUntilDestroyed`, the async
  pipe, or a signal conversion. A bare `.subscribe()` in a component
  is a leak until proven otherwise.
- Reactive forms with typed `FormGroup`/`FormControl` beat template
  forms for anything with validation, dynamic fields, or tests.

## Workflow

1. Sketch the route tree and lazy boundaries first; feature folders
   own their components, services, and models.
2. Model state before templates: what is a signal, what is a stream,
   what belongs in a service versus the component.
3. Build dumb presentational components (inputs in, events out) and
   one smart container per route that talks to services.
4. HTTP through interceptors for auth headers, error mapping, and
   retry policy; services return typed observables, never `any`.
5. Test components with TestBed and services with `HttpTestingController`;
   assert user-visible behaviour, not private fields.
6. Ship checklist: production build budgets enforced, route-level
   code splitting verified in the bundle report, SSR/prerender only
   where SEO or first paint actually needs it.

## Pitfalls

- Calling functions in templates that allocate or compute heavily;
  they re-run on every change-detection cycle. Use `computed` or pipes.
- Nested subscribes instead of `switchMap`/`concatMap`; the inner
  subscription outlives the outer and races the UI.
- `effect()` writing to signals it also reads, creating loops; effects
  are for side effects, derived state belongs in `computed`.
- Guards doing data fetching that resolvers or route data should own,
  leaving components to handle three states badly.
- Global CSS overrides fighting component encapsulation; use design
  tokens (CSS custom properties) instead of `::ng-deep` sprawl.
- Forgetting `trackBy`/`track` in lists, so Angular re-renders every
  row on each update.

## Testing and quality

- Unit-test services and form logic; component-test the interactions
  a user can actually perform.
- Run the production build in CI with bundle budgets so a heavy
  dependency is caught at review time.
- Profile with Angular DevTools before optimising: most slowness is
  change detection over big lists, not the framework.
