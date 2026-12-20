---
name: trpc-pro
description: Build end-to-end typesafe APIs with tRPC: routers, procedures, input validation, context, and React Query integration. Use when a TypeScript client and server share a repo.
category: web-development
---

# tRPC Pro

tRPC removes the API contract layer between a TypeScript client and server: define a procedure once and the client call, its input, and its output are all inferred. No codegen, no hand-written fetch wrappers.

## When to use
- Full-stack TypeScript apps (Next.js, Hono, Express) where client and server deploy together.
- Internal APIs where consumers are your own frontend, not third parties.
- Not for public APIs: external consumers need REST/OpenAPI, not your router types.

## Core concepts
- **Procedures.** `publicProcedure` and `protectedProcedure` (auth checked in middleware, user added to context). Queries read, mutations write; subscriptions stream.
- **Input validation.** Every procedure takes a Zod (or similar) schema via `.input()`; invalid input never reaches the handler and the type is inferred from the schema.
- **Context.** Per-request context carries session, db client, and request metadata; create it once in the adapter, never import globals in handlers.
- **Routers.** Compose feature routers (`postRouter`, `userRouter`) into one `appRouter`; export only its type to the client.
- **Client.** The React Query integration gives `useQuery`/`useMutation` with inferred data and error types, plus cache invalidation by procedure path.

## Workflow
1. Define the procedure with input schema and handler; throw `TRPCError` with a proper code (`UNAUTHORIZED`, `NOT_FOUND`, `BAD_REQUEST`).
2. Call it from the client; let inference catch mismatches at compile time.
3. Invalidate the affected queries after a mutation instead of refetching everything.

```ts
export const postRouter = router({
  byId: publicProcedure
    .input(z.object({ id: z.string() }))
    .query(async ({ ctx, input }) => {
      const post = await ctx.db.post.findUnique({ where: { id: input.id } });
      if (!post) throw new TRPCError({ code: 'NOT_FOUND' });
      return post;
    }),
});
```

## Pitfalls
- Returning raw db rows leaks columns; select or map the fields the client needs.
- Doing auth checks inside handlers instead of a protected procedure invites a forgotten check.
- Huge routers in one file; split by feature and merge.
- Treating tRPC as a public API: versioning and non-TS clients will hurt later.

## Checklist
- [ ] Every input validated with a schema
- [ ] Auth in middleware, user in context
- [ ] Errors as TRPCError codes, not bare throws
- [ ] Only the router type crosses to the client
- [ ] Mutations invalidate exactly the affected queries
