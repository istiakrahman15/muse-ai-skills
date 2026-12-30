---
name: grpc-pro
description: Professional gRPC development: Protocol Buffers schema design and evolution, the four RPC types, deadlines and cancellation, status codes and error details, interceptors, load balancing, and production deployment. Use when designing, reviewing, or debugging gRPC services.
category: backend-and-apis
---

# gRPC Pro

## Overview

gRPC is contract-first RPC over HTTP/2: you define services and
messages in Protocol Buffers, generate typed clients and servers, and
get streaming, deadlines, and structured errors as first-class
concepts. The wins are real (small binary payloads, codegen in every
language, bidirectional streaming), but so are the traps: schema
evolution rules are unforgiving, browser support needs a proxy, and
HTTP/2 connection behaviour surprises people used to REST load
balancing. Professional work means treating the .proto file as a
public API with compatibility rules, and deadlines as mandatory.

## When to use

- Designing internal service-to-service APIs where typed contracts
  and performance matter.
- Adding streaming (server push, client upload, bidirectional) to a
  system currently polling REST endpoints.
- Debugging deadline exceeded errors, connection churn, or load
  imbalance across replicas.
- Deciding between gRPC, REST/JSON, and GraphQL for a given surface.

## Core concepts

- Schema design: messages are the API. Field numbers are permanent:
  never reuse a removed field number, reserve deleted numbers and
  names, and only add new fields with new numbers. Renaming a field
  is wire-safe but breaks generated code and JSON transcoding, so
  treat names as stable too. Prefer explicit presence (`optional`,
  wrapper types, or `oneof`) where "not set" differs from zero.
- Compatibility: adding fields and enum values is safe; removing,
  renumbering, or changing types is not. Old clients ignore unknown
  fields, new clients must handle missing ones. Run breaking-change
  detection (buf breaking) in CI against the main branch so an
  incompatible edit fails the build, not production.
- The four RPC types: unary for request/response, server streaming
  for feeds and large result sets, client streaming for uploads and
  telemetry batches, bidirectional for interactive sessions. Streaming
  is flow-controlled by HTTP/2; a slow consumer applies backpressure
  instead of buffering unboundedly, but only if you respect the
  library's readiness signals rather than writing in a tight loop.
- Deadlines and cancellation: every call gets a deadline, propagated
  across services so downstream work stops when the caller gives up.
  No deadline means a hung dependency hangs your thread pool forever.
  Servers must check context cancellation in long work and stop,
  not finish computing a response nobody will read. Retries without
  deadlines multiply load during outages.
- Errors: status codes are a small fixed set (INVALID_ARGUMENT,
  NOT_FOUND, ALREADY_EXISTS, PERMISSION_DENIED, UNAVAILABLE,
  DEADLINE_EXCEEDED, and friends). Map domain errors to codes
  deliberately and attach structured details (google.rpc.Status with
  ErrorInfo, BadRequest field violations) instead of encoding
  everything in the message string clients then parse.
- Interceptors: cross-cutting concerns (auth, logging, metrics,
  tracing, panic recovery) belong in server and client interceptors,
  applied uniformly. Metadata carries auth tokens and trace context;
  it is not a place for business payload. Validate authentication in
  an interceptor, authorise in the handler where the resource is
  known.
- Load balancing: HTTP/2 multiplexes many calls over one connection,
  so naive L4 balancing pins a client to one replica. Use client-side
  balancing (round_robin with a resolver), an L7 proxy, or a service
  mesh. Watch for the single-connection hotspot before blaming the
  server. Keepalive settings must match proxy idle timeouts or calls
  die on half-open connections.
- Retries and hedging: retry only idempotent methods, only on
  retryable codes (UNAVAILABLE, sometimes RESOURCE_EXHAUSTED), with
  backoff and jitter, inside the original deadline. Configure retry
  policy in the service config rather than hand-rolling loops that
  ignore deadlines.

## Workflow

1. Design the .proto contract first and review it like a public API:
   naming, field numbers, presence, pagination, error cases.
2. Set up buf (or protoc) codegen in CI, commit generated code or
   generate at build time consistently, and enable breaking checks.
3. Implement handlers thin: validate, call domain logic, map errors
   to status codes with details.
4. Add interceptors for auth, structured logging with method and
   status, metrics histograms, and tracing propagation.
5. Set client deadlines per method from latency budgets, configure
   retries only where idempotent, and choose the balancing strategy
   for your deployment topology.
6. Load test with realistic concurrency; check per-replica balance,
   connection counts, and behaviour when a replica is killed
   mid-stream.
7. Roll out schema changes additively: deploy servers that understand
   new fields before clients that send them.

## Pitfalls

- Reusing a deleted field number for a new meaning, silently
  corrupting data for old clients.
- No deadlines anywhere, then a cascading hang during the first
  dependency outage.
- Returning INTERNAL with a stack trace in the message, leaking
  internals and giving clients nothing actionable.
- Expecting browsers to call gRPC directly; they need gRPC-Web plus
  a proxy (Envoy) or a transcoding gateway, with streaming limits.
- Giant unary messages near the default 4MB limit instead of
  streaming or paginating; raising limits without bound invites OOM.
- Blocking calls on async runtimes (or the reverse) and thread pool
  exhaustion under load.
- Treating metadata keys case-sensitively or stuffing large values
  into headers, which proxies reject.
- Versioning by copying the whole service (v2) for an additive
  change that protobuf compatibility already handles.

## Testing and quality

- Unit test handlers with fake contexts, including cancelled and
  deadline-exceeded contexts.
- Integration tests over a real channel (in-process transport where
  available) covering interceptors, error details, and streaming
  backpressure.
- Contract safety in CI: buf lint and buf breaking against the
  released schema; a failing check blocks merge.
- Compatibility test: previous release client against new server and
  vice versa for any schema change.
- Monitor RED metrics per method (rate, errors by status code,
  duration percentiles) and alert on UNAVAILABLE and
  DEADLINE_EXCEEDED rates, which are your outage signals.
