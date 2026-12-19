---
name: zod-pro
description: Validate and parse data with Zod: schemas, inference, transforms, refinements, error handling, and JSON Schema conversion. Use when defining runtime validation in TypeScript.
category: web-development
---

# Zod Pro

A practical guide to Zod, the TypeScript-first schema validation library: define a schema once, get runtime parsing plus the static type from `z.infer`.

## Overview

Zod's core idea: schemas are values. `parse` either returns typed, transformed data or throws a `ZodError` with structured issues; `safeParse` returns a discriminated result instead. Because the type is inferred from the schema, validation and types can never drift apart.

## When to use

- API request/response validation (with Hono, Express, Next.js route handlers).
- Environment variable and config parsing at startup.
- Form validation shared between client and server.
- Parsing untrusted JSON (webhooks, third-party APIs, localStorage).

## Core concepts

- **Primitives and coercion.** `z.string()`, `z.number()`, `z.boolean()`, `z.coerce.number()` for query strings and form data. String formats: `z.email()`, `z.url()`, `z.uuid()`, `z.iso.datetime()`.
- **Objects.** `z.object({...})` strips unknown keys by default; `z.strictObject` rejects them, `z.looseObject` keeps them. `.partial()`, `.required()`, `.pick()`, `.omit()`, `.extend()`, `.keyof()`.
- **Unions.** `z.union([...])` tries each option; `z.discriminatedUnion('type', [...])` is faster and gives better errors for tagged data.
- **Transforms and pipes.** `.transform(fn)` maps output; `z.pipe(a, b)` validates, transforms, then validates again (e.g. string to Date with range check). `z.preprocess` is legacy; prefer pipes.
- **Refinements.** `.refine(fn, message)` for custom checks, `.superRefine` for multiple issues with paths. Async refinements require `parseAsync`.
- **Defaults and optionality.** `.optional()`, `.nullable()`, `.default(value)` (also makes input optional), `.catch(fallback)` to recover instead of failing.
- **Error handling.** `error.issues` with `path` and `message`; `z.treeifyError(error)` / `z.flattenError(error)` for form-friendly shapes. Custom messages per check.
- **JSON Schema.** `z.toJSONSchema(schema)` for OpenAPI/tool definitions; `z.fromJSONSchema` for the reverse.

## Practical workflow

**1. Define once, infer the type.**
```ts
import { z } from 'zod';

const CreatePost = z.object({
  title: z.string().min(1).max(120),
  tags: z.array(z.string()).max(5).default([]),
  publishAt: z.iso.datetime().transform((s) => new Date(s)).optional(),
});
type CreatePost = z.infer<typeof CreatePost>;
type CreatePostInput = z.input<typeof CreatePost>; // publishAt is string here
```

**2. Parse at the boundary, trust inside.**
```ts
const result = CreatePost.safeParse(await req.json());
if (!result.success) {
  return Response.json({ errors: z.treeifyError(result.error) }, { status: 400 });
}
const post = result.data; // fully typed, transforms applied
```

**3. Validate env at startup** so misconfiguration fails fast with a readable list instead of a runtime crash later.

**4. Cross-field rules** with `.refine((d) => d.end > d.start, { path: ['end'] })` so the error lands on the right field.

## Pitfalls

- `z.infer` is the output type; with transforms/defaults the input type differs — use `z.input` for what callers pass.
- `.default()` does not run validation on the default in older patterns; keep defaults valid.
- Coercion is permissive: `z.coerce.number()` turns `""` into `0` and `null` into `0`; guard when that matters.
- Async refinements with sync `parse` throw; use `parseAsync`/`safeParseAsync`.
- Recursive schemas need `z.lazy(() => schema)` or getters; plain self-reference fails at definition time.
- Error messages from unions can be noisy; discriminated unions fix most of it.

## Checklist

- [ ] Every external input parsed at the boundary, never cast with `as`
- [ ] Types derived with `z.infer`/`z.input`, not duplicated by hand
- [ ] Discriminated unions for tagged variants
- [ ] Errors returned as structured issues, not raw throws
- [ ] Env/config schema parsed once at startup
- [ ] Schemas shared between client and server where possible
