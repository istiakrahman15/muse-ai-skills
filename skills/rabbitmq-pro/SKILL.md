---
name: rabbitmq-pro
description: Professional RabbitMQ work: exchange and routing design, publisher confirms, consumer acknowledgements and prefetch, quorum queues, dead-letter handling, retries with backoff, and cluster operations. Use when designing, reviewing, or debugging RabbitMQ messaging.
category: backend-and-apis
---

# RabbitMQ Pro

## Overview

RabbitMQ is a message broker built around routing: producers publish
to exchanges, bindings route to queues, consumers acknowledge after
processing. Reliability is not a default you inherit; it is the sum
of durable queues, persistent messages, publisher confirms, manual
acknowledgements, and quorum replication, each of which you must
turn on deliberately. Professional work means designing the routing
topology and the failure paths (retries, dead letters, poison
messages) before writing the happy-path consumer.

## When to use

- Designing asynchronous workflows, task queues, or event routing
  between services.
- Debugging lost messages, stuck queues, redelivery loops, or memory
  alarms blocking publishers.
- Choosing between RabbitMQ, Kafka, and a database-backed job queue.
- Hardening a broker for production: clustering, TLS, monitoring.

## Core concepts

- Exchanges and routing: direct exchanges route by exact routing
  key, topic exchanges by pattern (`order.*.created`), fanout
  broadcasts, headers match on attributes. Producers should publish
  to exchanges with meaningful routing keys and never know queue
  names; consumers own their queues and bindings. That decoupling is
  the point of the broker.
- Reliability chain: a message survives a broker restart only if the
  queue is durable, the message is persistent (delivery mode 2), and
  it reached disk. Publisher confirms tell the producer the broker
  accepted responsibility; without confirms, a publish is
  fire-and-forget and silent loss is possible on connection drops.
  Use confirms with asynchronous tracking, not one-by-one waits that
  destroy throughput.
- Acknowledgements: manual ack after successful processing, nack or
  reject on failure. Auto-ack means the broker forgets the message
  the moment it is sent, so a consumer crash loses work. Prefetch
  (`basic.qos`) bounds unacked messages per consumer; without it, one
  slow consumer hoards the queue while others idle. Set prefetch
  from processing time and message size, not by copying a blog value.
- Quorum queues: the replicated queue type for data safety, built on
  Raft. Classic mirrored queues are deprecated and removed in modern
  versions. Quorum queues cost more disk and latency, so use them
  where loss matters and classic queues for transient work. Streams
  are the append-only, replayable option when consumers need to
  re-read history.
- Dead letters and retries: a dead-letter exchange captures rejected,
  expired, or over-length messages. Immediate requeue on failure
  creates a hot loop for poison messages; instead retry with delay
  (TTL plus dead-letter back to the main queue, or the delayed
  message plugin) and a bounded attempt count carried in headers.
  After the limit, park the message in a dead-letter queue a human
  or a tool can inspect and replay.
- Idempotency: delivery is at-least-once in every reliable
  configuration. Consumers must tolerate duplicates: dedupe on a
  message ID or business key, make writes upserts, and check state
  transitions before applying them. Exactly-once end to end is not
  on offer; design for it at the application level.
- Ordering: a single queue with a single consumer preserves publish
  order. Multiple consumers, retries, and priority queues all break
  it. If order matters per entity, route by entity key to a fixed
  set of queues (consistent hashing exchange) or accept and handle
  out-of-order events with version checks.
- Backpressure and alarms: memory and disk alarms block publishers
  broker-wide. A queue nobody consumes grows until it takes the
  broker down, so set queue length limits, message TTLs where
  appropriate, and alerts on queue depth and consumer count, not
  just broker CPU.

## Workflow

1. Model the events and commands first: who publishes, who consumes,
   what routing keys mean, and what happens when a consumer is down
   for an hour.
2. Design topology as code (definitions file, Terraform, or the
   Kubernetes operator), never by clicking in the management UI.
3. Decide the reliability level per flow: quorum or classic queue,
   confirms on, manual acks, prefetch value, retry policy, DLQ.
4. Implement consumers to be idempotent and to ack only after the
   side effect is committed; log message IDs for traceability.
5. Load test with realistic message sizes and consumer counts; watch
   queue depth, ack rates, and confirm latency.
6. Chaos test: kill a broker node, kill consumers mid-processing,
   publish during a partition, and verify no loss and no duplicates
   beyond what idempotency absorbs.
7. Operate: dashboards for queue depth, publish/ack rates, unacked
   counts, connection churn, and alarm state; alert on depth growth
   and zero consumers.

## Pitfalls

- Auto-ack consumers and non-persistent messages on the flow that
  handles payments, discovered only after the first broker restart.
- One giant queue for everything, so a slow message type blocks
  urgent work and scaling means scaling everything.
- Retrying by immediate requeue: a poison message spins a CPU and
  blocks the queue head for everyone.
- Publishing without confirms and assuming the TCP write meant the
  broker stored it.
- Huge messages through the broker. Store the payload in object
  storage and publish a reference; brokers are not file systems.
- Creating a connection per message or a channel per publish.
  Connections are expensive; channels are cheap but not thread-safe,
  so pool channels per thread.
- Clustering across datacentres with classic queues and hoping
  partitions resolve themselves. Use federation or shovel between
  sites, quorum queues within a site.
- No TTL or length limit on queues fed by external producers.

## Testing and quality

- Integration tests against a real broker (Testcontainers), covering
  routing keys, DLQ behaviour, and redelivery after consumer crash.
- Contract tests for message schemas; version messages and make
  consumers tolerant of unknown fields.
- Test the retry budget: a permanently failing message must land in
  the DLQ after the configured attempts, with headers intact.
- Verify confirms and acks under node kill during load, and measure
  how long queues take to drain after an outage.
- Review management UI metrics in staging for unacked growth, which
  usually means a consumer acking late or not at all.
