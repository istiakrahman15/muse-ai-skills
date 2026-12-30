---
name: elasticsearch-pro
description: Professional Elasticsearch work: index and mapping design, analyzers, Query DSL and relevance tuning, aggregations, shard sizing, ingest pipelines, ILM, and cluster operations. Use when designing, reviewing, or debugging Elasticsearch search and analytics.
category: data-and-security
---

# Elasticsearch Pro

## Overview

Elasticsearch is a distributed search and analytics engine built on
Lucene segments. Every design decision follows from three facts:
documents are immutable (an update is a delete plus a reindex),
mappings are largely fixed once an index exists, and relevance is a
scoring model you tune, not a boolean filter. Professional work means
designing mappings and analyzers before indexing, keeping shards at a
sane size, and treating the cluster as stateful infrastructure that
needs snapshots, not as a database you can casually restart.

## When to use

- Designing an index for product search, logs, or analytics.
- Debugging why a query returns nothing, everything, or the wrong
  ranking.
- Sizing shards, planning ILM rollover, or recovering a red cluster.
- Choosing between Elasticsearch, OpenSearch, and a plain database
  full-text index.

## Core concepts

- Mapping first: define explicit mappings for every field you query.
  Dynamic mapping guesses types from the first document and guesses
  wrong in production (a numeric-looking string becomes a long, then
  a real string fails to index). `text` fields are analyzed for
  full-text search; `keyword` fields are exact values for filters,
  sorting, and aggregations. Most string fields need both: a `text`
  field with a `.keyword` sub-field.
- Analyzers: an analyzer is character filters, a tokenizer, and token
  filters (lowercase, stop words, stemming, synonyms). The analyzer
  applied at index time must match the one at search time for terms
  to meet. Test with the `_analyze` API before blaming the query.
  Language matters: English stemming on Bangla or German text
  produces garbage tokens, so pick the analyzer per field language.
- Query DSL: `match` is analyzed full-text; `term` is exact and
  unanalyzed, so `term` on a `text` field almost never matches what
  you expect. Structure queries as `bool` with `must` for scored
  relevance and `filter` for unscored yes/no conditions; filters are
  cached and faster. Use `minimum_should_match` deliberately instead
  of hoping `should` clauses rank sensibly by default.
- Relevance: default BM25 scoring rewards term frequency and rarity.
  Tune with field boosts (`title^3`), `multi_match` types
  (`best_fields` vs `cross_fields`), and function score only when you
  can measure the change. Build a small judged query set (queries
  with known good results) before tuning, or every change is a guess.
  Explain API (`_explain`) shows exactly why a document scored as it
  did.
- Shards and replicas: a shard is a Lucene index; too many small
  shards waste heap and slow every query, too few huge shards make
  recovery and rebalancing painful. Aim for shards in the tens of GB
  for search, smaller for logs with short retention. Replicas give
  read throughput and availability, not write speed; each replica
  indexes every document again. One primary shard per index is fine
  until data or query load proves otherwise.
- Ingest and ILM: ingest pipelines parse and enrich documents at
  index time (grok/dissect for logs, geoip, date parsing). Index
  Lifecycle Management rolls time-series indices over by size or age
  and moves them through hot, warm, cold, and delete phases. For
  logs, data streams plus ILM is the supported pattern; hand-rolled
  daily indices with a cron delete job are the pattern that breaks.
- Near-real-time: documents are searchable after the next refresh
  (default 1s). Lowering refresh interval for bulk loads and raising
  it after is a standard trick; setting it to 0 hoping for instant
  search just burns CPU. Durability comes from the translog and
  replicas, not from refresh.
- Aggregations: bucket aggregations (terms, date_histogram) group,
  metric aggregations compute. Terms aggregations on high-cardinality
  fields are approximate and memory-hungry; use composite aggregation
  for paging through all buckets. Aggregating on a `text` field is
  disabled for a reason: fielddata loads the whole inverted index
  into heap.

## Workflow

1. Write down the queries first: fields filtered, sorted, aggregated,
   and full-text searched. The mapping is derived from the queries,
   not from the source document shape.
2. Define explicit mappings and analyzers, test analyzers with
   `_analyze`, and index a realistic sample, including edge cases
   (empty strings, mixed languages, very long text).
3. Build the judged query set and baseline relevance before tuning.
4. Size shards from expected volume and retention; set replicas for
   the availability you actually need.
5. Add ILM and snapshot lifecycle policies before go-live, and test a
   restore. An untested snapshot is not a backup.
6. Load test with production-like queries; watch heap, GC, search
   thread pool rejections, and merge pressure, not just latency.
7. Plan reindexing: mapping changes mean a new index plus an alias
   swap. Always query through an alias so reindexing is invisible to
   clients.

## Pitfalls

- Using Elasticsearch as a primary database. It has no transactions,
  no joins worth the name, and updates are reindexes. Keep the source
  of truth elsewhere and rebuild the index from it.
- `term` queries on analyzed `text` fields, and `match` queries where
  an exact keyword filter was meant.
- Dynamic mapping in production, then a mapping conflict takes
  indexing down at 3am.
- Thousands of tiny daily indices with one shard each: cluster state
  bloat, slow queries, and heap spent on shard overhead.
- Deep pagination with `from`/`size` beyond 10,000 hits. Use
  `search_after` with a stable sort for paging through results.
- Wildcard and regexp queries with a leading wildcard, which scan the
  term dictionary and melt nodes under load.
- Forgetting security: a cluster reachable without authentication is
  a data breach waiting for a scanner. Enable TLS and authentication,
  and never expose port 9200 to the internet.
- Heap above 32GB (loses compressed oops) or heap set to most of RAM
  leaving nothing for the OS page cache that Lucene relies on.

## Testing and quality

- Integration tests against a real single-node cluster (Testcontainers
  or the official test framework), not mocks: mapping and analyzer
  behaviour is the thing under test.
- Relevance regression tests: the judged query set runs in CI and
  fails when expected documents drop out of the top results.
- Test the reindex-and-alias-swap procedure on staging data before
  you need it during an incident.
- Monitor cluster health, unassigned shards, JVM heap and GC,
  indexing and search latency percentiles, and snapshot success.
  Alert on yellow/red and on snapshot failure, not on CPU alone.
- Verify ILM actually deletes: check index ages against the policy
  monthly, because a silently failing ILM fills disks.
