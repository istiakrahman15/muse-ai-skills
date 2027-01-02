---
name: websocket-pro
description: Professional WebSocket development: connection lifecycle, heartbeats, reconnection with backoff, rooms and presence, scaling with pub/sub, and security. Use when building, reviewing, or debugging realtime features.
category: backend-and-apis
---

# WebSocket Pro

## Overview
WebSockets give a persistent, full-duplex connection over one TCP
socket, ideal for chat, live dashboards, games, and collaborative
editing. The protocol is simple; production behaviour is not.
Heartbeats, reconnection, backpressure, and multi-instance fan-out
are where realtime features succeed or quietly rot.

## When to use
- Server push with low latency and frequent small messages.
- Bidirectional features: chat, presence, live cursors, games.
- Prefer SSE for one-way feeds and plain HTTP polling when updates
  are rare; do not pay socket complexity for nothing.

## Core concepts
- Handshake and auth: authenticate during upgrade (cookie or a
  short-lived token), authorize per room or channel, and never trust
  client-claimed identity in messages.
- Message protocol: typed envelopes (`{type, payload, id}`), version
  them, validate every inbound message against a schema, and cap
  message size.
- Heartbeats: ping/pong on an interval, terminate dead sockets, and
  set idle timeouts so proxies do not silently drop connections.
- Reconnection: exponential backoff with jitter, resume tokens or
  last-event ids so clients can catch up instead of refetching all.
- Rooms and presence: join/leave bookkeeping, presence with expiry,
  and cleanup on disconnect; presence lies unless it times out.
- Scaling: one process holds its sockets; fan out across instances
  with Redis pub/sub or a broker, and use sticky sessions only when
  your design truly needs them.
- Backpressure: watch `bufferedAmount`, drop or coalesce stale
  updates for slow clients, and never queue unboundedly.

## Workflow
1. Define message types and validation before writing handlers.
2. Authenticate at upgrade; authorize each subscription.
3. Add heartbeat, idle timeout, and graceful shutdown draining.
4. Implement client reconnect with backoff and state resync.
5. Load-test connection count and message rate; add pub/sub fan-out
   before the second instance, not after.

## Common pitfalls
- No heartbeat, so dead connections leak and presence ghosts remain.
- Reconnect storms after a deploy because clients retry in lockstep.
- Broadcasting to everyone and filtering on the client.
- Treating delivery as guaranteed; design idempotent handlers and
  acknowledgements where loss matters.
- Forgetting origin checks and rate limits on the upgrade endpoint.

## Quality checklist
- Auth at upgrade, schema validation and size caps on messages.
- Heartbeat, timeouts, and backoff-with-jitter reconnection live.
- Slow-client backpressure handled; queues bounded.
- Multi-instance fan-out tested, shutdown drains cleanly.
