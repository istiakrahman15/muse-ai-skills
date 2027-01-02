---
name: sqlite-pro
description: Professional SQLite development: schema design, WAL mode, indexes and query plans, migrations, backups, and embedded or edge deployment. Use when building, reviewing, or debugging SQLite databases.
category: data-and-security
---

# SQLite Pro

## Overview
SQLite is a full SQL database in a single file and a small library,
used in phones, browsers, desktop apps, and increasingly on servers
and the edge. It is not a toy: with WAL mode, good indexes, and
disciplined transactions it handles serious read-heavy workloads.
Its limits are real too: one writer at a time and no network
protocol, so design around them instead of discovering them.

## When to use
- Embedded, mobile, desktop, and offline-first applications.
- Small to medium web apps that want zero-ops persistence.
- Local caches, test databases, and single-file data distribution.

## Core concepts
- Pragmas that matter: `journal_mode=WAL` for concurrent readers,
  `foreign_keys=ON` (off by default, per connection),
  `busy_timeout` to ride out writer contention, `synchronous=NORMAL`
  under WAL for a sane durability and speed balance.
- Types: storage classes and type affinity, not strict columns,
  unless you declare `STRICT` tables. Validate at the app layer or
  with `CHECK` constraints.
- Indexes: `EXPLAIN QUERY PLAN` shows scans vs searches; add
  composite indexes matching filter plus sort order. Partial and
  expression indexes cover hot subsets cheaply.
- Transactions: wrap multi-statement writes; use `BEGIN IMMEDIATE`
  when you will write, so contention fails early, not mid-work.
- Full-text search with FTS5 and JSON functions are built in; reach
  for them before adding another service.
- Migrations: version with `PRAGMA user_version`, apply forward-only
  steps in transactions, and test upgrading from old fixtures.
- Backups: use the online backup API or `VACUUM INTO`, never copy a
  live WAL database file by hand. Test restores.

## Workflow
1. Design schema with foreign keys, checks, and unique constraints.
2. Set pragmas on every connection from one shared helper.
3. Profile slow queries with `EXPLAIN QUERY PLAN` before indexing.
4. Ship migrations keyed on `user_version`, tested from old data.
5. Schedule verified backups; monitor file size and WAL growth.

## Common pitfalls
- Forgetting `foreign_keys=ON` on new connections.
- Long write transactions blocking every other writer.
- Storing dates and booleans inconsistently; pick ISO text or epoch
  integers and stick to it.
- Copying the `.db` file while WAL writes are in flight.
- Assuming `ALTER TABLE` can do everything; plan table rebuilds for
  constraint changes.

## Quality checklist
- WAL, foreign keys, and busy timeout set on every connection.
- Hot queries use indexes, verified with query plans.
- Migrations tested from the oldest supported schema.
- Backups automated and a restore actually rehearsed.
