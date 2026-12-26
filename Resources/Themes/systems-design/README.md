# Systems design

Guides for a system in production: how it is cut, what it stores, what it calls, how it ships, and how a person can tell it is failing. This is review practice drawn from the domain, data, and reliability summaries. It is not an interview workbook.

- [Architecture: dependencies, boundaries, and resilience](architecture-boundaries-and-resilience.md) — which way dependencies point, what "layer" means, timeouts and bulkheads.
- [Domain-driven design and Conway's law](domain-and-conway.md) — bounded contexts, aggregates, and the team shape that emits them.
- [Distributed systems](distributed-systems.md) — Waldo's seam, idempotency, consistency as a menu, service boundaries.
- [Persistence](persistence.md) — mapping, transactions, N+1, and the migration window.
- [Delivery](delivery.md) — the pipeline, expand-contract, config, flags.
- [Performance and operability](performance-and-operability.md) — USE, percentiles, golden signals, SLOs.
- [Path review: entry to sink](path-review.md) — untrusted input, the helper's real return, and the write left behind.

In-process shared memory is [concurrency](../code-quality/concurrency.md), under code quality. Lamport, FLP, and Gilbert and Lynch are listed on the distributed guide; the guide itself says skill integration follows.
