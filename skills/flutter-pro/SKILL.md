---
name: flutter-pro
description: Build production Flutter apps: widget architecture, state management, navigation, and platform builds. Use when writing, reviewing, or debugging Flutter/Dart code.
category: web-development
---

# Flutter Pro

## Overview

Flutter rewards structure: widgets describe UI, state lives in one clear place,
and platform differences are isolated behind small abstractions. Most Flutter
pain comes from state smeared across widgets and rebuilds nobody can explain.
This skill keeps both under control.

## When to use

- Building or reviewing a Flutter app for Android, iOS, web, or desktop.
- Choosing state management, navigation, or folder structure.
- Debugging jank, rebuild storms, or layout overflow errors.
- Preparing release builds and store submissions.

## Core concepts

- **Widgets are configuration, not objects.** A widget is an immutable
  description; the element tree does the work. Keep `build` methods pure and
  cheap: no network calls, no heavy computation, no side effects in `build`.
- **const everywhere it fits.** `const` constructors let Flutter skip rebuilding
  whole subtrees. The analyzer lint `prefer_const_constructors` is your friend.
- **State has one owner.** Local ephemeral state (a checkbox) stays in
  `StatefulWidget`; shared app state belongs in a state management solution
  (Riverpod, Bloc, Provider). Pick one per app and use it consistently; mixing
  three is how state bugs breed.
- **Lift state up, pass callbacks down.** Data flows down as constructor
  parameters, events flow up as callbacks. Reaching into parent state from a
  child couples them permanently.
- **Keys matter in lists.** When list items can reorder, give each a stable
  `ValueKey` from the data id, or Flutter will reuse the wrong element state.
- **Layout is constraints down, sizes up.** Overflow errors mean a child wants
  more space than its parent allows. `Expanded`/`Flexible` inside `Row`/`Column`,
  `ListView` for scrollable content, never unbounded height inside a column.
- **Navigation is a stack you manage.** Use a declarative router (go_router)
  for deep links and web URLs; plain `Navigator.push` is fine for simple apps.
  Guard routes for auth in the router redirect, not in every screen.

## Workflow

1. Sketch the widget tree and state ownership before writing code.
2. Build static UI with fake data first; wire real data second.
3. Run on a real device early: emulators hide performance and permission issues.
4. Profile jank with DevTools timeline before optimizing blindly.
5. Test: widget tests for UI logic, unit tests for state, one golden path
   integration test per release.

## Platform notes

- Permissions, signing, and store metadata differ per platform; isolate them.
- Release builds: `--release`, obfuscate with split debug info, test the exact
  artifact you ship, not just debug mode.
- Keep platform channels thin: pass data, not behavior, across the boundary.

## Pitfalls

- Calling `setState` after `dispose` (guard with `mounted` or cancel streams).
- Creating controllers/futures inside `build` so they reset every rebuild.
- Huge widget files: extract widgets by responsibility, not by line count alone.
- Ignoring text scaling and small screens; test at 320dp width and 1.3x font.
- Catching every exception and showing a blank screen instead of an error state.

## Checklist

- [ ] build methods pure, const used, no work in build
- [ ] One state management approach, state has a single owner
- [ ] Lists keyed, overflow-free at small sizes and large text
- [ ] Loading, empty, and error states for every async screen
- [ ] Release build tested on a real device
