---
name: react-native-pro
description: Build cross-platform mobile apps with React Native and Expo: navigation, native modules, performance, and store release. Use when shipping one codebase to iOS and Android.
category: web-development
---

# React Native Pro

React Native renders real native views from React components. With Expo on top, most apps never touch Xcode or Android Studio until release time, but the platform differences still exist and still matter.

## When to use
- One team shipping iOS and Android with shared business logic.
- Apps that need native feel: gestures, maps, camera, push notifications.
- Not for heavy 3D/games or when a PWA honestly covers the need.

## Core concepts
- **Expo first.** Managed workflow, Expo Router for file-based navigation, EAS Build/Submit for store binaries. Drop to a dev build when a native module needs custom code.
- **Lists.** `FlatList`/`FlashList` with stable keys and memoized row components; a `ScrollView` of hundreds of rows is a performance bug.
- **Styling.** Flexbox with density-independent units; respect safe areas, dark mode, and dynamic font sizes instead of fixed pixel layouts.
- **Navigation state.** Deep links, auth-gated stacks, and back-button behaviour on Android are design decisions, not afterthoughts.
- **Offline and sync.** Assume connectivity drops: cache reads, queue writes, and show sync state honestly.

## Workflow
1. Prototype in Expo Go; move to a development build as soon as you add a native dependency.
2. Test on a low-end Android device early; it is where jank and memory limits show up.
3. Ship OTA JS updates for small fixes, but store releases for native changes; never OTA a breaking native change.

```tsx
<FlatList
  data={posts}
  keyExtractor={(p) => p.id}
  renderItem={({ item }) => <PostRow post={item} />}
  ListEmptyComponent={<EmptyState />}
/>
```

## Pitfalls
- Inline functions/objects in `renderItem` re-render every row; memoize rows and callbacks.
- Storing secrets in the app bundle; anything shipped to a phone is public.
- Ignoring Android back button and iOS swipe-back differences.
- Testing only on a flagship phone and a fast network.

## Checklist
- [ ] Expo Router, deep links handled
- [ ] Virtualized lists, memoized rows
- [ ] Safe areas, dark mode, font scaling respected
- [ ] Offline behaviour defined and visible
- [ ] EAS build profiles for preview and production
