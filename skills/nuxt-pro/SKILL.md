---
name: nuxt-pro
description: Professional Nuxt development: file-based routing, SSR and hybrid rendering, useFetch data fetching, Nitro server routes, modules, SEO, and deployment. Use when writing, reviewing, or debugging Nuxt applications.
category: web-development
---

# Nuxt Pro

## Overview

Nuxt is Vue with the hard parts decided: file-based routing, server
rendering through the Nitro engine, auto-imports, and a module
ecosystem. Professional Nuxt work means using those decisions instead
of re-implementing them: fetch data the way Nuxt expects so SSR and
hydration agree, put backend logic in server routes rather than a
separate service you did not need, and choose a rendering mode per
route instead of one global guess.

## When to use

- Building or reviewing a Nuxt site or app: marketing pages, docs,
  dashboards, e-commerce front ends.
- Debugging hydration mismatches, double data fetching, or payload
  bloat.
- Adding server API routes, auth, SEO metadata, or image optimisation.
- Choosing between SSR, SSG, SPA mode, and hybrid rendering, and
  deploying the result.

## Core concepts

- Rendering modes are per-route: `routeRules` in `nuxt.config` can
  prerender marketing pages, SSR dynamic ones, cache API responses
  with `swr` or `isr`, and make an admin section client-only
  (`ssr: false`). Hybrid rendering is the default answer; a single
  global mode usually means some pages are slower or staler than they
  need to be.
- Data fetching: `useFetch` and `useAsyncData` run on the server,
  serialise the result into the payload, and reuse it on hydration.
  Plain `$fetch` in setup runs twice (server and client) or only on
  the client, depending where you put it. Give `useAsyncData` a stable
  key, use `lazy: true` when navigation should not block, and
  `server: false` only for data that genuinely cannot render on the
  server. Watch `pick`/`transform` to keep payloads small: everything
  fetched on the server ships to the browser in the HTML.
- Auto-imports: components, composables, and Vue/Nuxt utilities are
  imported automatically. That is a feature, not magic to fight, but
  it means naming collisions and mystery identifiers happen. Keep
  composables in `composables/` with clear names (`useCart`, not
  `useData`), and check `.nuxt/types` when an import resolves to
  something unexpected.
- Server routes: `server/api/` files become Nitro endpoints with
  `defineEventHandler`, typed via `readBody`, `getQuery`, and
  `getRouterParam`. This is a real backend: validate input (zod works
  well), check auth on every handler, and never trust that a route is
  "only called by our frontend". Secrets live in `runtimeConfig`
  server-only keys; anything under `runtimeConfig.public` is shipped
  to the browser, so treat it as published.
- State: `useState` for SSR-safe shared state with a unique key; Pinia
  (via `@pinia/nuxt`) when state grows into stores with actions and
  devtools needs. A module-level `ref` in a composable is shared
  across requests on the server and leaks one visitor's data into
  another's page; that is the classic Nuxt security bug.
- Routing and layouts: `pages/` maps to routes, `[id].vue` is a param,
  `[...slug].vue` a catch-all. Layouts wrap pages, middleware
  (`middleware/*.ts`, `defineNuxtRouteMiddleware`) guards them, and
  `navigateTo` handles redirects. Route middleware runs on server and
  client; guard browser-only APIs with `import.meta.client` or use
  `<ClientOnly>` for components that cannot SSR.
- SEO and head: `useSeoMeta` and `useHead` per page, with title
  templates in config. Server-rendered meta is what crawlers and link
  previews read; setting it in `onMounted` is setting it too late.
  Add canonical URLs, Open Graph images, and a sitemap
  (`@nuxtjs/sitemap`) for public sites.
- Modules over hand-rolling: `@nuxt/image` for responsive images,
  `@nuxtjs/tailwindcss` or UnoCSS for styling, `@nuxt/content` for
  Markdown-driven sites, `@nuxt/eslint` for lint integration. Check a
  module's Nuxt compatibility and maintenance before adopting it; an
  abandoned module is a future migration.

## Workflow

1. Scaffold with `nuxi init`, pick TypeScript, and set strict mode;
   Nuxt's generated types (`nuxi typecheck`) catch route and config
   mistakes early.
2. Map routes and rendering modes first: which pages prerender, which
   SSR, which are app-like and client-only. Encode it in `routeRules`.
3. Build pages with layouts and components; fetch with `useFetch`,
   handle `pending` and `error` states explicitly instead of assuming
   data exists.
4. Put data access behind server routes when it needs secrets, auth,
   or aggregation; call them with `useFetch('/api/...')` so SSR does
   not make a pointless HTTP round trip to itself.
5. Add auth as route middleware plus server-side checks on every API
   handler. Middleware hiding a page is UX, not security.
6. Optimise: `@nuxt/image` with explicit sizes, lazy-load below-fold
   components (`Lazy` prefix), and check the payload size of SSR
   pages in the network tab.
7. Deploy with the right Nitro preset for the target (Node server,
   Vercel, Netlify, Cloudflare, static). Verify environment variables
   map to `runtimeConfig` (`NUXT_` prefix) on the actual platform,
   and smoke-test a cold page load, not only client navigation.

## Pitfalls

- Hydration mismatches from `Date.now()`, `Math.random()`, locale
  formatting, or browser APIs during SSR. Render deterministic output
  on the server, then update on the client after mount.
- Double fetching: `$fetch` in setup plus `useFetch` for the same
  data, or refetching on hydration because keys differ between server
  and client.
- Secrets in `runtimeConfig.public`, in `app.config`, or in a
  composable that ships to the client bundle.
- Shared module-level state leaking between SSR requests.
- Prerendering pages that contain per-user data, or SSR-ing static
  marketing pages and paying server cost for identical HTML.
- Catch-all error handling that renders a soft 404 with status 200;
  use `createError({ statusCode: 404 })` so crawlers and monitors see
  the truth.
- Giant payloads from fetching whole collections to display three
  fields; select and transform on the server.
- Upgrading Nuxt or a module without reading migration notes; Nuxt
  majors move directory conventions (for example the `app/` directory
  in Nuxt 4) and old tutorials stop matching your project.

## Testing and quality

- Component tests with Vitest and `@nuxt/test-utils` for composables
  and components that use Nuxt APIs; plain Vue Test Utils for pure
  components.
- End-to-end tests (Playwright) against a built app (`nuxi build` then
  preview), covering a cold SSR load, client navigation, and one
  server-route flow. Dev mode hides prerender and payload bugs.
- Check rendered HTML directly for SEO-critical pages: title, meta,
  canonical, and main content present without JavaScript.
- Run `nuxi typecheck` and ESLint in CI; auto-imports make unused or
  misspelled identifiers easy to miss by eye.
- Measure Core Web Vitals on the deployed build; image sizing and
  payload trimming usually move LCP more than code micro-optimisation.
