---
name: fastapi-pro
description: Professional FastAPI development: typed endpoints, Pydantic validation, dependency injection, async data access, auth, and safe deployment. Use when writing, reviewing, or debugging FastAPI code.
category: backend-and-apis
---

# FastAPI Pro

## Overview

FastAPI is at its best when types carry the contract: Pydantic models
validate input, response models shape output, and dependencies hold the
cross-cutting concerns. Professional FastAPI is mostly discipline around
that contract: thin route functions, services that do the work, async
used only where it actually helps, and errors that clients can act on.

## When to use

- Building or reviewing a FastAPI service or a single router.
- Debugging validation errors, slow endpoints, or event-loop blocking.
- Designing auth, pagination, background jobs, or file uploads.
- Hardening deployment (uvicorn/gunicorn workers, proxy headers, HTTPS).

## Core concepts

- Separate request, response, and database models. Never return an ORM
  object directly; a `response_model` is also a security boundary that
  stops password hashes and internal fields leaking by accident.
- Dependencies (`Depends`) own auth, pagination, and session lifecycle.
  Yield dependencies must close what they open, even on exceptions.
- `async def` only for non-blocking I/O. A blocking call (sync DB driver,
  `requests`, heavy CPU) inside an async route stalls every request on
  that worker; use a plain `def` route (threadpool) or move the work out.
- Status codes are part of the API: 201 with a Location for creates,
  204 for empty success, 409 for conflicts, 422 only from validation.
- Settings come from the environment via `pydantic-settings`, validated
  at startup so a missing secret fails fast, not on first request.

## Workflow

1. Define the contract first: request/response models, status codes,
   and error shape, then check the generated OpenAPI docs read well.
2. Write the service function with plain inputs and outputs; keep the
   route a thin adapter that parses, authorises, and serialises.
3. Add auth as a dependency with explicit scopes per route; test the
   unauthorised and wrong-scope cases, not only the happy path.
4. Paginate every list endpoint from day one (limit/offset or cursor),
   with a server-side maximum page size.
5. Test with `TestClient` or `httpx.AsyncClient`, overriding
   dependencies instead of mocking internals.
6. Deploy checklist: multiple workers behind a proxy, `--proxy-headers`
   only from trusted proxies, request-id logging, health endpoint that
   checks real dependencies, docs disabled or protected in production
   if the API is private.

## Pitfalls

- Mutable default arguments and shared module-level state leaking
  between requests; per-request state belongs in dependencies.
- `BackgroundTasks` is not a job queue: work is lost on restart and
  has no retries. Use Celery, RQ, or Arq for anything that must finish.
- Returning `dict` without a response model silently changes shape
  when the underlying object gains a field.
- CORS `allow_origins=["*"]` with credentials is rejected by browsers
  and unsafe; list real origins.
- Uploads: stream large files, cap size, and never trust the client
  filename or content type when saving to disk.
- Long-lived DB sessions in dependencies: one session per request,
  commit explicitly, roll back on error.

## Testing and quality

- Contract-test the OpenAPI schema in CI so breaking changes are
  reviewed, not discovered by clients.
- Test validation edges (missing fields, wrong types, oversized
  payloads) and permission boundaries for every route.
- Load-test the slowest endpoint before scaling workers; most FastAPI
  slowness is N+1 queries or blocking calls, not the framework.
