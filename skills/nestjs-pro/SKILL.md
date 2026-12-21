---
name: nestjs-pro
description: Build production NestJS APIs: modules, dependency injection, guards, pipes, validation, and testing. Use when writing, reviewing, or structuring a NestJS backend.
category: backend-and-apis
---

# NestJS Pro

## Overview

NestJS gives Node backends an opinionated architecture: **modules** group features,
**controllers** handle HTTP, **providers** (services) hold business logic, and
**dependency injection** wires it together. Professional Nest means thin controllers,
testable services, validation at the boundary, and cross-cutting concerns (auth,
logging, errors) handled once with guards, interceptors, and filters instead of
copy-pasted into every handler.

The through-line: let the framework do the plumbing, keep your code about the domain.

## When to use

- Building or reviewing a NestJS REST or GraphQL API.
- Structuring modules for a growing codebase (feature modules, shared module).
- Adding authentication/authorization, validation, or file uploads.
- Debugging DI errors ("Nest can't resolve dependencies") or circular imports.
- Writing unit/e2e tests with the Nest testing utilities.

## Core concepts

- **Modules.** One feature module per domain area (`UsersModule`, `OrdersModule`).
  A module declares its controllers, providers, imports, and exports. Only exported
  providers are visible to other modules — that boundary is the point. Avoid a
  giant `AppModule` that registers everything; `AppModule` should mostly import
  feature modules.
- **Dependency injection.** Inject via constructor parameters with type tokens.
  Prefer constructor injection over property injection. For interfaces or config
  values, register a custom provider with a string/symbol token and `@Inject()`.
  Default scope is singleton; request-scoped providers cost performance and bubble
  up the dependency tree — use them only when you truly need per-request state.
- **Controllers stay thin.** Parse input, call a service, return the result. No
  business rules, no direct database access in controllers. Return plain objects;
  let interceptors/serializers shape the response.
- **DTOs + validation.** Every request body gets a DTO class with `class-validator`
  decorators, and a global `ValidationPipe({ whitelist: true, transform: true })`.
  `whitelist` strips unknown fields (mass-assignment protection), `transform`
  coerces types. Never trust `req.body` directly.
- **Guards for auth.** Authentication (who are you) and authorization (may you do
  this) belong in guards, applied per-route, per-controller, or globally with
  `@UseGuards` / `APP_GUARD`. Read the authenticated user with a custom
  `@CurrentUser()` param decorator instead of reaching into `req` everywhere.
- **Pipes, interceptors, filters.** Pipes transform/validate input; interceptors
  wrap the handler (logging, caching, response mapping, timeouts); exception
  filters turn thrown errors into a consistent error response shape. Throw Nest's
  `HttpException` subclasses (`NotFoundException`, `ConflictException`) from
  services; never return error objects as if they were success.
- **Configuration.** Use `@nestjs/config` with a validated env schema (Joi or zod)
  so the app fails fast at boot on missing config instead of at first request.
  Never read `process.env` scattered through services; inject `ConfigService`.
- **Database access.** Keep ORM calls (Prisma, TypeORM, Drizzle) inside services or
  a repository layer, never in controllers. Wrap multi-write operations in a
  transaction. Map entities to response DTOs so internal columns (password hashes,
  flags) never leak through serialization.

## Workflow

1. Sketch the feature: routes, DTOs, service methods, module boundaries.
2. Generate scaffolding (`nest g resource`) only as a starting point; delete what
   you don't need rather than leaving dead CRUD.
3. Write the service logic first with unit tests (mock providers via
   `Test.createTestingModule`).
4. Add controller + DTOs + validation, then guards for protected routes.
5. Add an e2e test (supertest against the Nest app) for the happy path and one
   auth/validation failure.
6. Check the boot log: every module initialized, no unresolved dependencies,
   routes mapped as expected.

## Common pitfalls

- **Circular dependencies** between modules — usually a sign the boundary is wrong;
  extract the shared piece into its own module before reaching for `forwardRef`.
- **Forgetting to export** a provider, then importing the module and still getting
  DI errors.
- **Validation pipe not global**, so some routes accept unvalidated bodies.
- **Leaking entities**: returning ORM objects directly exposes every column.
- **Business logic in controllers or guards**, making it untestable and duplicated.
- **Blocking the event loop** with sync CPU work in a handler; offload to a queue
  (BullMQ) or worker.
- **No global exception filter**, so error responses differ per route.

## Checklist

- [ ] Feature modules with clear exports; `AppModule` only composes.
- [ ] Thin controllers; logic in injectable services.
- [ ] DTO + global `ValidationPipe` with `whitelist` and `transform`.
- [ ] Auth in guards; `@CurrentUser()` instead of raw `req`.
- [ ] Consistent error shape via exception filter; proper HTTP status codes.
- [ ] Config validated at boot; secrets only from env, never committed.
- [ ] Unit tests for services, e2e tests for critical routes.
- [ ] Responses mapped to DTOs; no internal fields leaked.
