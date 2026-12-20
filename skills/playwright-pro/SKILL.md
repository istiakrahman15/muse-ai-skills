---
name: playwright-pro
description: Test web apps end to end with Playwright: locators, auto-waiting, network mocking, tracing, and CI. Use when writing or debugging browser tests.
category: web-development
---

# Playwright Pro

Playwright drives real Chromium, Firefox, and WebKit from one API, with auto-waiting built in. Most flaky suites are not Playwright problems; they are tests that assert on timing instead of state.

## When to use
- End-to-end flows: signup, checkout, upload, multi-step forms.
- Cross-browser checks and mobile viewport emulation.
- Debugging a failure from a trace instead of re-running blindly.

## Core concepts
- **Locators over selectors.** Prefer `getByRole`, `getByLabel`, `getByText`; they mirror how users and assistive tech see the page and survive class-name churn.
- **Auto-waiting.** Actions and web-first assertions (`expect(locator).toBeVisible()`) retry until timeout. Never add `waitForTimeout` to fix a race; wait for the state you actually need.
- **Isolation.** Each test gets a fresh browser context. Share login via `storageState` saved by a setup project, not by logging in through the UI in every test.
- **Network control.** `page.route()` mocks or blocks requests; use it for error states and slow APIs, but keep a few unmocked smoke tests against the real backend.
- **Trace viewer.** `trace: 'on-first-retry'` records DOM snapshots, network, and console per step; open the trace before guessing.

## Workflow
1. Write the test as user steps: navigate, act by role/label, assert visible outcome.
2. Run headed locally (`--headed`, `--debug`) while writing; run headless in CI with retries only to collect traces, not to hide flakes.
3. On failure, read the trace and error context first; fix the locator or the app, not the timeout.

```ts
import { test, expect } from '@playwright/test';
test('user can save a draft', async ({ page }) => {
  await page.goto('/posts/new');
  await page.getByLabel('Title').fill('Hello');
  await page.getByRole('button', { name: 'Save draft' }).click();
  await expect(page.getByText('Draft saved')).toBeVisible();
});
```

## Pitfalls
- CSS/XPath locators tied to layout break on redesign; role and label locators break only when the UX actually changes.
- Asserting immediately after a click without a web-first assertion races the network.
- One giant test covering five flows gives one useless failure; split by outcome.
- Mocking everything proves the mock works, not the app.

## Checklist
- [ ] Locators by role/label/text, no brittle CSS chains
- [ ] No fixed sleeps; web-first assertions only
- [ ] Auth via storageState setup project
- [ ] Trace on first retry in CI, artifacts uploaded
- [ ] A small unmocked smoke set against the real stack
