---
name: electron-pro
description: Professional Electron development: main and renderer processes, secure IPC with context isolation, preload bridges, packaging and auto-update, and native integration. Use when building, reviewing, or debugging Electron desktop applications.
category: web-development
---

# Electron Pro

## Overview

Electron builds cross-platform desktop apps from web technology by
embedding Chromium and Node.js. The architecture is two worlds: a
main process with full operating-system access that owns windows,
menus, tray icons, and file access, and sandboxed renderer
processes that draw the UI. Almost every Electron security incident
comes from blurring that line, so the discipline is simple: the
renderer is untrusted web content, and the only bridge between the
two worlds is a narrow, explicit IPC surface exposed through a
preload script.

## When to use

- Desktop tools that need deep OS integration (files, tray, global
  shortcuts, notifications) with a web UI your team already knows.
- Wrapping an existing React, Vue, or Svelte app as an installable
  desktop product.
- Internal tools where shipping one codebase to Windows, macOS, and
  Linux matters more than binary size.

## Core concepts

- Processes: one main process (`app`, `BrowserWindow`, `Menu`,
  `Tray`, `dialog`, `shell`), one renderer per window, and optional
  utility processes for heavy or crash-prone work. Keep the main
  process lean and responsive; a blocked main process freezes every
  window.
- Security defaults: `contextIsolation: true`, `nodeIntegration:
  false`, and `sandbox: true` on every window. The renderer gets no
  Node APIs; a preload script uses `contextBridge.exposeInMainWorld`
  to publish a small, typed API object and nothing else.
- IPC design: `ipcMain.handle` with `ipcRenderer.invoke` for
  request-response, `webContents.send` for main-to-renderer events.
  Validate every argument in the main process as if it came from a
  hostile web page, because one day it might: check types, ranges,
  and that file paths stay inside allowed directories.
- Navigation and windows: deny `window.open` and in-app navigation
  to untrusted URLs with `setWindowOpenHandler` and `will-navigate`
  guards, open external links in the system browser via
  `shell.openExternal` after checking the protocol, and set a strict
  Content Security Policy on local pages.
- Packaging: electron-builder or Electron Forge produce installers
  per platform (NSIS or MSI, DMG and notarised app bundles, AppImage
  or deb). Code signing on Windows and macOS is not optional for
  distribution; unsigned builds trigger scary warnings and blocked
  auto-updates.
- Auto-update: `electron-updater` or the built-in `autoUpdater`
  checks a release feed, downloads in the background, and installs
  on restart. Sign updates, serve them over HTTPS, and test the
  update path from the previous shipped version, not just fresh
  installs.
- Native feel: application menus per platform conventions, keyboard
  shortcuts that do not fight the OS, dark mode following
  `nativeTheme`, window state persistence, and single-instance lock
  so double-clicking the icon focuses the existing window.

## Workflow

1. Scaffold with a maintained template (Electron Forge or
   electron-vite) so dev, build, and packaging wiring is standard.
2. Define the preload bridge first: list every capability the UI
   needs, expose exactly those functions, and type the bridge so the
   renderer compiles against it.
3. Implement handlers in the main process with argument validation
   and least-privilege file and network access.
4. Build installers for all target platforms in CI, sign and
   notarise, and smoke-test the packaged app, not only the dev run.
5. Wire auto-update to a real release channel and verify upgrading
   from the last public version before announcing a release.

## Common pitfalls

- Turning on `nodeIntegration` or disabling context isolation to
  make a tutorial work; that gives any XSS in the renderer full
  machine access.
- Exposing raw `ipcRenderer` or generic `send(channel, ...)` through
  the preload, which hands the renderer every channel you add later.
- Loading remote web content into a privileged window; if you must
  show remote pages, isolate them in a separate sandboxed view with
  no bridge.
- Forgetting code signing and notarisation until release day, then
  discovering macOS Gatekeeper and Windows SmartScreen block your
  users.
- Doing heavy synchronous work (large file parsing, crypto, zipping)
  in the main process and freezing the whole UI.

## Quality checklist

- Every window: context isolation on, node integration off, sandbox
  on, strict CSP, navigation guards in place.
- Preload bridge is a narrow typed API; IPC handlers validate all
  input and confine file paths.
- Installers signed (and notarised on macOS), built in CI for each
  platform, and smoke-tested as packaged builds.
- Auto-update verified from the previous shipped version over HTTPS.
- Menus, shortcuts, theme, and window state behave natively on each
  platform; single-instance behaviour decided deliberately.
