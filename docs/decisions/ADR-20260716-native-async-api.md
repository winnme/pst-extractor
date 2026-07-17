# ADR-20260716-native-async-api

## Context

The existing API opens and reads PST files synchronously. File I/O therefore
blocks the Node.js event loop, and the named-property map was also shared
globally across all open files. Version 2 is intended to add a cancellable API
for server and batch applications without removing the synchronous object
family.

## Problem statement

The decision is whether asynchronous PST reading should be implemented as a
native Promise/random-access API, a worker-thread facade, or an exclusively
asynchronous replacement main API. It covers the runtime baseline, ownership,
traversal, and compatibility.

## Criteria

- Event-loop behavior and backpressure
- Migration effort for existing users
- Implementation and operational effort
- Extensibility for custom data sources
- Error, cancellation, and resource model

## Top 3 alternatives

### 1) Native async I/O (selected)

Promise-based positional readers uniformly support paths, file handles,
buffers, and custom sources. A dedicated async object family provides lazy
traversal and attachment streaming.

### 2) Worker-thread facade (not selected)

The existing synchronous parser runs unchanged in workers. This isolates CPU
and I/O blocking, but adds copying, pooling, and deployment overhead and makes
custom readers more difficult.

### 3) Async-first with removal of the sync API (not selected)

All parser paths and objects are replaced. This produces the smallest surface
in the long term, but forces every user to migrate immediately.

## Comparison table

| Criterion                        | Weight | Native async | Worker facade | Async-first |
| -------------------------------- | -----: | -----------: | ------------: | ----------: |
| Event loop / backpressure        |   30 % |            5 |             4 |           5 |
| Migration                        |   25 % |            4 |             5 |           1 |
| Implementation/operations effort |   20 % |            4 |             2 |           1 |
| Data sources                     |   15 % |            5 |             2 |           5 |
| Lifecycle / cancellation         |   10 % |            5 |             3 |           5 |

## Weighted evaluation

Native async scores 4.45/5, the worker facade 3.45/5, and async-first 3.15/5.
Native async provides the best balance of controlled migration, data-source
flexibility, and runtime behavior.

## Decision rationale

Version 2 adds `AsyncPSTFile.open()` and a dedicated async object family.
Readers are positional and return exact ranges. Path and buffer readers belong to
the PST instance; custom readers remain caller-owned by default. `AbortSignal`,
stable error codes, and idempotent close apply across the new surface.

Node.js 22 and pnpm become required. The upgrade and correction of the
incorrectly static, file-specific named-property map justify version 2.0.0. The
synchronous object family remains available.

Worker threads are not part of this change. Benchmarks measure throughput,
event-loop delay, and memory. A worker pool will be evaluated only as a
separate initiative if CPU parsing measurably blocks.

## Consequences

- Applications can safely use multiple files and independent folder iterators in
  parallel.
- Attachment streaming is the default; complete buffering is constrained by
  limits.
- The compatible `getNextChild()` cursor remains stateful and cannot be used in
  parallel.
- The old static property-map methods are removed in favor of `PSTFile`
  instance methods.
- Existing users must upgrade to Node.js 22, but can retain their synchronous
  traversal.
- CPU-intensive parser parts remain under observation and will be evaluated
  through the benchmark.
