---
name: django-pro
description: Professional Django development: ORM query design, migrations, DRF APIs, auth, and safe deployment. Use when writing, reviewing, or debugging Django or Django REST Framework code.
category: backend-and-apis
---

# Django Pro

## Overview

Django rewards teams that lean into its batteries: the ORM, migrations,
admin, auth, and forms solve the boring parts so application code can stay
about the domain. Professional Django is mostly discipline around those
batteries: querysets that do not explode into N+1 queries, migrations that
are safe to deploy, settings split by environment, and views that stay thin
while business logic lives in services or model methods.

## When to use

- Building or reviewing a Django project, app, or DRF API.
- Debugging slow pages, N+1 queries, or migration conflicts.
- Designing models, permissions, background jobs, or caching.
- Hardening settings and deployment (gunicorn, static files, HTTPS).

## Core concepts

- Apps are bounded contexts: one app per domain area, models imported
  across apps sparingly, shared code in a small core app.
- Querysets are lazy: `select_related` for FK joins, `prefetch_related`
  for many-to-many and reverse FK, `only`/`defer` rarely and carefully.
- Migrations are code: review generated migrations, never edit an applied
  one, use `SeparateDatabaseAndState` and data migrations with
  `apps.get_model` (historical models, not live imports).
- DRF: serializers validate input, viewsets stay thin, permissions are
  explicit per view, pagination is on by default.
- Auth: use Django auth or a vetted package; never roll password hashing,
  session, or token logic by hand.

## Workflow

1. Model first: fields, constraints (`UniqueConstraint`, `CheckConstraint`),
   indexes for real query patterns, `__str__` and ordering defined.
2. Write the queryset, then check it with `django-debug-toolbar` or
   `connection.queries` in a test before optimising blindly.
3. Add the view/serializer with explicit permissions and tests using
   `APITestCase` or pytest-django, factories over fixtures.
4. Generate and read the migration; test it against a copy of realistic
   data when it alters existing columns.
5. Deploy checklist: `DEBUG=False`, `ALLOWED_HOSTS`, secret from env,
   `collectstatic`, HTTPS redirect, secure cookies, `check --deploy`.

## Pitfalls

- N+1 in templates and serializers: count queries in tests with
  `assertNumQueries` for list endpoints.
- Signals hiding control flow: prefer explicit service calls; signals only
  for truly decoupled side effects.
- Fat views and fat models both rot: put multi-model workflows in a
  service function inside a transaction.
- `bulk_create`/`update` skip `save()` and signals by design; know which
  side effects you are bypassing.
- Timezones: `USE_TZ=True`, store UTC, convert at display; naive datetimes
  are bugs waiting for a deadline.
- Raw SQL needs parameters, never string formatting, even for internal ids.

## Testing and quality

- Test permissions and querysets, not just happy-path responses: who can
  see and mutate each object is the security boundary.
- Keep factories minimal; a test that needs twenty objects is testing the
  factory, not the feature.
- Run migrations in CI from scratch so a broken migration graph fails
  before production does.
