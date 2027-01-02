---
name: firebase-pro
description: Professional Firebase development: Authentication, Firestore data modelling and security rules, Cloud Functions, Storage, Hosting, and cost control. Use when building, reviewing, or debugging Firebase applications.
category: backend-and-apis
---

# Firebase Pro

## Overview
Firebase is Google's app platform: Authentication, Firestore, Cloud
Functions, Storage, Hosting, and messaging behind client SDKs. Its
strength is speed to a working product; its risk is that client access
is direct, so security rules and data modelling carry the weight a
backend would normally carry. Treat rules as your API authorization
layer, not as an afterthought.

## When to use
- Mobile or web apps needing auth, realtime data, and file storage
  without running a server.
- Prototypes that must become real products without a rewrite.
- Push notifications (FCM) and analytics in one console.

## Core concepts
- Authentication: email, phone, and OAuth providers; custom claims
  for roles. Verify ID tokens on any custom backend, never trust a
  client-sent user id.
- Firestore: documents and collections, denormalise for reads, design
  queries first and shape data to match. Composite indexes are
  declared in `firestore.indexes.json`; missing-index errors link
  straight to the fix.
- Security rules: default deny, then allow per path with
  `request.auth.uid` ownership checks and field validation
  (`request.resource.data`). Test rules with the emulator and
  `@firebase/rules-unit-testing` before deploying.
- Cloud Functions: triggers (Firestore, Auth, Storage, HTTPS
  callable) for anything privileged: payments, admin writes,
  notifications. Keep functions idempotent; triggers can retry.
- Storage rules mirror Firestore rules; validate size and content
  type on upload paths.
- Emulator Suite: Auth, Firestore, Functions, Storage, Hosting
  locally. Develop and run CI against emulators, not production.
- Cost: Firestore bills per read/write/delete and egress. Avoid
  unbounded listeners, paginate with cursors, cache static data, and
  set budget alerts. A runaway listener is the classic surprise bill.

## Workflow
1. Model collections around the screens and queries you need.
2. Write security rules with the data model, plus rule unit tests.
3. Build against the emulator suite; seed realistic data.
4. Move privileged logic to callable functions with auth checks.
5. Deploy rules, indexes, functions, and hosting as separate,
   reviewed steps (`firebase deploy --only ...`).
6. Watch usage and set budget alerts before launch traffic.

## Common pitfalls
- Shipping permissive rules (`allow read, write: if true`) from a
  tutorial into production.
- Trusting client-computed prices, roles, or timestamps; use server
  timestamps and function-side validation.
- Deep nesting and unbounded arrays in documents (1 MiB limit).
- Listening to whole collections where a query with `limit` belongs.
- Storing secrets in client config expectations: the web API key
  identifies the project, rules protect the data.

## Quality checklist
- Rules default-deny, ownership-checked, and covered by unit tests.
- Indexes committed; no missing-index errors in production logs.
- Privileged writes only through functions with auth verification.
- Emulator-based tests run in CI; budget alerts configured.
