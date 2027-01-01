---
name: remix-pro
description: Professional Remix and React Router framework development: nested routes, loaders and actions, forms and fetchers, sessions, progressive enhancement, and deployment. Use when building, reviewing, or debugging Remix applications.
category: web-development
---

# Remix Pro

## Overview

Remix is a full-stack React framework built on web fundamentals:
nested routes, server loaders and actions, real HTML forms, and
HTTP caching. Since Remix merged into React Router, the same model
ships as React Router framework mode, so skills transfer directly
between the two. The core idea is that the URL, the route hierarchy,
and the network are the state management: data loads in parallel per
route segment, mutations go through form actions, and the UI
revalidates instead of hand-syncing a client cache.

## When to use

- Content-heavy or form-heavy web apps where SEO, fast first paint,
  and working-without-JavaScript behaviour matter.
- CRUD and dashboard apps that benefit from nested layouts with
  independent data loading per segment.
- Teams that want server rendering without a separate API layer for
  every screen.

## Core concepts

- Nested routes: each route module can export a component, a
  `loader` (GET data), an `action` (mutations), `meta`, `links`,
  and error or hydrate fallbacks. Parent and child loaders run in
  parallel on the server, so a layout and its page never waterfall.
- Loaders and actions run only on the server. Return data with the
  framework helpers, throw `Response` objects for redirects and
  errors, and keep secrets, database clients, and API keys inside
  `.server` modules so they can never leak into the client bundle.
- Forms and fetchers: `<Form>` posts to the route action and works
  before hydration; `useFetcher` submits without navigation for
  inline edits, likes, and search-as-you-type. After an action, all
  active loaders revalidate automatically, which removes most manual
  cache invalidation.
- Pending and optimistic UI: `useNavigation` and fetcher state
  expose submission status; render optimistic values from the
  submitted form data, then let revalidation confirm the truth.
- Sessions and auth: cookie session storage (`createCookieSessionStorage`)
  or database-backed sessions, with the session read in loaders and
  written in actions. Guard routes in the loader, not in the
  component, and always set `httpOnly`, `sameSite`, and `secure`
  cookie flags in production.
- Errors: `ErrorBoundary` per route catches loader and action
  failures at the segment that failed, so one broken widget does not
  blank the whole page. Expected errors (validation, not found)
  return data; unexpected ones throw.
- Caching: loaders set real `Cache-Control` headers, and document
  and data requests can be cached at the CDN like any HTTP response.
  Use `headers` exports to merge parent and child cache policy
  deliberately instead of by accident.

## Workflow

1. Model the URL and route tree first; let nested segments mirror
   the layout and the data each segment owns.
2. Write loaders that fetch exactly what their segment renders, in
   parallel, and return typed data the component consumes with
   `useLoaderData`.
3. Handle every mutation in an action: validate on the server,
   return field errors as data, redirect on success for full-page
   forms, and let revalidation refresh the UI.
4. Add pending states and optimistic updates only where the wait is
   visible; keep the no-JavaScript path working throughout.
5. Set cache headers per route, test with JavaScript disabled, and
   verify the production build on the real adapter (Node, Cloudflare,
   Deno, or another runtime) rather than only in dev.

## Common pitfalls

- Fetching in components with effects instead of loaders, which
  reintroduces waterfalls and loading spinners Remix exists to
  remove.
- Importing server code into a route component: keep database and
  secret access in `.server` files and let the build enforce it.
- Returning validation errors by throwing, which sends them to the
  error boundary instead of back to the form fields.
- Forgetting that actions must authorise every mutation themselves;
  hiding a button in the UI is not access control.
- Caching personalised loader responses at a shared CDN; mark
  private data `private` or `no-store`.

## Quality checklist

- Every route loads its own data in a loader; no component-level
  fetching for page data.
- Mutations validate and authorise on the server, return field
  errors as data, and revalidate cleanly.
- Secrets and database access live in `.server` modules only.
- Forms work without JavaScript; pending and optimistic states are
  honest about what the server confirmed.
- Cache headers set deliberately per route, private data never
  shared-cached, and error boundaries scoped per segment.
