---
name: kafka-pro
description: Professional Apache Kafka work: topic and partition design, idempotent producers, consumer groups and offsets, schema evolution, delivery semantics, dead-letter handling, and lag monitoring. Use when designing, reviewing, or debugging Kafka-based systems.
category: backend-and-apis
---

# Kafka Pro

## Overview

Kafka is a distributed commit log, not a message queue with extra
steps. Records are appended to partitioned topics, retained by time or
size rather than deleted on consumption, and read by consumer groups
that track their own offsets. That model buys replay, decoupling, and
throughput, but it also means ordering, duplication, and schema
evolution are design decisions you make explicitly. Professional Kafka
work is mostly being honest about those three things before production
makes the decision for you.

## When to use

- Designing event-driven services, change-data-capture pipelines, or
  stream processing on Kafka.
- Debugging consumer lag, rebalancing storms, duplicate processing, or
  poison messages blocking a partition.
- Choosing partition counts, keys, retention, and compaction for a
  topic.
- Reviewing producer/consumer configuration for durability and
  delivery guarantees.

## Core concepts

- Topics, partitions, keys: a partition is the unit of parallelism and
  of ordering. Records with the same key land in the same partition
  and keep their relative order; records without keys are spread for
  throughput. Choose the key for the ordering you actually need
  (usually the aggregate id, such as `orderId`), and watch for hot
  keys that overload one partition while others idle.
- Partition count is hard to change well: increasing partitions breaks
  key-to-partition mapping for existing keys, so ordering across the
  change is lost. Size partitions for target throughput and consumer
  parallelism up front, with headroom, and remember each partition
  costs file handles, memory, and recovery time on brokers.
- Producers: set `acks=all` with `min.insync.replicas=2` (or more) for
  anything you cannot lose, enable idempotence
  (`enable.idempotence=true`, the default in modern clients) so retries
  do not duplicate records, and bound retries by
  `delivery.timeout.ms` rather than infinite hope. Compression
  (`lz4` or `zstd`) usually pays for itself in network and disk.
- Delivery semantics, stated plainly: at-most-once loses records,
  at-least-once duplicates them, exactly-once inside Kafka is possible
  with transactions but ends at Kafka's boundary. The moment a consumer
  writes to a database or calls an API, you are back to at-least-once
  plus idempotent handling. Design consumers to be safely re-runnable:
  deduplicate on a stable event id or use upserts keyed by business id.
- Consumer groups and offsets: one partition is read by at most one
  consumer in a group, so consumers beyond the partition count sit
  idle. Commit offsets only after processing succeeds; auto-commit on
  a timer commits records you may not have handled. Manual commit
  after handling, with `max.poll.records` tuned so a batch finishes
  well inside `max.poll.interval.ms`, avoids both loss and
  rebalance-triggering stalls.
- Rebalancing: members joining or leaving reassign partitions and pause
  consumption. Cooperative-sticky assignment reduces the pause.
  Frequent rebalances usually mean processing is slower than
  `max.poll.interval.ms`, GC pauses, or deploys without graceful
  shutdown. Fix the cause; raising timeouts only hides it.
- Schemas: events are a public API. Use a schema registry (Avro, JSON
  Schema, or Protobuf) with backward-compatibility checks in CI.
  Adding an optional field with a default is safe; renaming, removing,
  or retyping a field breaks consumers you may not know exist. Never
  publish a bare JSON blob whose shape lives only in one team's code.
- Retention and compaction: time/size retention suits event streams;
  log compaction keeps the latest record per key and suits changelog
  or state topics. Compaction is not immediate and tombstones (null
  values) are how deletes propagate. Do not use a compacted topic as a
  database and then act surprised by its query model.
- Dead-letter topics: a record that always fails (bad schema, poison
  payload) blocks its partition if you retry forever. After bounded
  retries with backoff, route it to a DLQ topic with the original
  headers, error, and timestamp, then alert on DLQ depth. A DLQ nobody
  monitors is a bin, not a strategy.

## Workflow

1. Write the event contract first: name in past tense (`OrderPlaced`),
   key, schema, ordering requirement, retention, and who consumes it.
   Events describe facts, not commands, unless you mean a command.
2. Decide delivery semantics per flow and write down where duplicates
   are absorbed (idempotency key, unique constraint, version check).
3. Create topics through infrastructure as code with explicit
   partitions, replication factor (3 in production), and
   `min.insync.replicas`; disable broker auto-topic-creation so typos
   fail loudly instead of creating empty topics.
4. Configure producers for durability (`acks=all`, idempotence,
   compression, sensible `linger.ms`/`batch.size`) and consumers for
   manual offset commits after successful handling.
5. Add security from the start: TLS, SASL or mTLS authentication, and
   ACLs scoped per application to the topics it owns. A shared
   superuser credential for every service is an incident report
   waiting for a date.
6. Instrument before launch: consumer lag per group and partition,
   producer error rate, DLQ depth, broker under-replicated partitions.
   Lag that grows during peak and never recovers is a capacity bug,
   not a monitoring curiosity.
7. Test failure modes deliberately: kill a broker, stall a consumer,
   replay a topic into a fresh group, and confirm the system recovers
   without manual offset surgery.

## Pitfalls

- Treating Kafka as a queue and deleting the mental model of replay;
  then a bug fix requires reprocessing and nobody knows the offsets.
- No key, or a random key, where ordering per entity mattered, giving
  `OrderShipped` before `OrderPlaced` to downstream consumers.
- One giant partition count "for scale" that makes every rebalance and
  broker restart slow, or one partition that caps all parallelism.
- Auto-commit enabled with slow processing, losing records on crash
  between commit and handling.
- Retrying a poison message forever at the head of a partition while
  lag alerts fire and nothing behind it moves.
- Schema changes shipped without compatibility checks, breaking
  consumers in other teams at deploy time.
- Exactly-once claims that ignore the database write or HTTP call
  outside the Kafka transaction.
- Consumer `session.timeout.ms` and heartbeat settings copied from a
  tutorial, causing rebalances under normal GC or deploy behaviour.
- Storing secrets or personal data in events without thinking about
  retention: the log keeps copies long after the database row is
  deleted, which matters for erasure requests.

## Testing and quality

- Unit-test producer/consumer logic with the record handling separated
  from the client, so business rules do not need a broker.
- Integration-test with Testcontainers Kafka (or an embedded broker)
  for serialisation, schema compatibility, offset behaviour, and DLQ
  routing; mocks of `KafkaProducer` prove almost nothing.
- Contract-test schemas in CI against the registry compatibility mode
  before merging a producer change.
- Load-test with realistic key distribution; uniform random keys hide
  hot-partition problems that production keys will find.
- Rehearse replay: resetting a consumer group to an earlier offset in
  staging should be a documented, boring operation, not archaeology.
