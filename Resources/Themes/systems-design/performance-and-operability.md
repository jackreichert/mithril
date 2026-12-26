# Performance & Operability

> **Systems design.** Measure before you change: USE-method resource hygiene, latency percentiles, query cost models, SLOs/error budgets, and the telemetry that makes failure visible. **Primary skills:** [`skills/code-quality.md`](../../../skills/code-quality.md) (performance) · [`skills/observability.md`](../../../skills/observability.md) · agents `mithril-code-quality`, `mithril-observability`. Supporting: [`skills/persistence.md`](../../../skills/persistence.md), [`skills/delivery.md`](../../../skills/delivery.md), [`skills/code-quality.md`](../../../skills/code-quality.md). A path that leaves a resource open is [path review](path-review.md).

## The idea in one paragraph

Performance work fails when it follows fashion instead of a measurement. *Systems Performance* gives the method: find the bottleneck, then change that bottleneck. Latency is a distribution, so a mean hides the tail that users actually hit. At the database, cost is the index, the columns you select, and the pagination, and N+1 is the [persistence guide's](persistence.md) lazy-load failure showing up as load. Operability is the same discipline once the system is in production. *Site Reliability Engineering* (2016) sets a target and an error budget, the allowed shortfall, and instruments latency, traffic, errors, and saturation. High-cardinality events and a trace let you ask a new question without shipping a new dashboard, and without logging personal data. Skip the measurement, and the system stops being fast and diagnosable under load.

## The arc (how the ideas build)

- **Clarity first, then measure** (Code Complete ch. 25-26; *A Philosophy of Software Design* ch. 20; Effective Java item 67). Write a clear correct program, measure, tune the hot spot, and measure again. Intuition about which line is hot is unreliable. Do not contort the first draft for speed. Do not cite cleanliness as a reason to keep an obviously quadratic loop.
- **USE method** (Gregg, *Systems Performance*, 2nd ed., copyright page 2021). For each resource, check errors, then utilization, then saturation. Errors come first because they are usually objective, and caches are a poor fit because they improve when busy. The same walk applies to a lock's hold time, a pool queue, and a process-table limit. The method carries, and a specific tool command dates.
- **Percentiles, not averages** (DDIA ch. 1; SRE ch. 6). A mean of 50ms beside a p99 of 3s is a bad experience on the slow requests. Latency needs a tail, not only a mean. Put the SLO on a percentile.
- **The database cost model** (Winand, *SQL Performance Explained*; Petrov, *Database Internals*). A B-tree keeps many keys on a page so the tree stays short, and an LSM flushes immutable runs that a merge must compact. You do not minimize read, write, and space amplification together. The SQL needs a left prefix of the WHERE, an ORDER BY that index can serve, and named columns, because `SELECT *` breaks a covering index. OFFSET discards a growing prefix, a seek remembers the last key and needs a unique order, and N+1 is the [persistence guide's](persistence.md) version of the same blindness.
- **SLOs and error budgets** (SRE ch. 1, 3-4). An SLI is a measurement users would recognize, and an SLO is a target on that indicator over a window. The error budget is the allowed shortfall: risky change is acceptable while it remains, and reliability work comes first when it is gone. 100% reliability is the wrong target, and most outages follow a change.
- **Golden signals + observability** (SRE ch. 6; *Observability Engineering*). Latency, traffic, errors, and saturation belong on every user-facing path. Page on a symptom that threatens users and has a response. A trace is events that share an identity across process boundaries. High-cardinality fields make one journey debuggable, and they are also how personal data leaks, so leave that data out of the event.
- **A cost that spans files** ([path review](path-review.md)). A lint of one file misses a resource opened on one side of a path and left open on the other. Name that hand-off. An N+1 stays a [persistence](persistence.md) finding, and this guide does not send it to path review to be judged again.
- **Hunt the defect with a method** (Agans). Make it fail, quit thinking and look, change one thing at a time, and keep an audit trail. If you didn't fix it, it ain't fixed: a vanished symptom is not a fix. The nine rules do not classify the bug. They keep the search honest.
- **Do not crown a root cause** (Cook, 1998). A catastrophe is a combination of failures, each necessary and none sufficient alone. The system was already running degraded, and hindsight makes the path look obvious. The same people are producing and defending at the same time. A postmortem that crowns one root cause has not used the essay.

## Key concepts & frameworks

- **USE method.** Errors, then utilization, then saturation, on every resource. The second edition's method carries. Tool commands date.
- **Latency percentiles.** p50, p95, p99. An average used alone is a warning.
- **Query cost model.** Index the left prefix and the order. Name the columns. Bound the page with a seek, not a growing offset.
- **N+1.** One query per element. The same smell as in the persistence guide.
- **Four golden signals.** Latency, traffic, errors, saturation. Latency includes a tail.
- **SLI / SLO / error budget.** An indicator users recognize, a target over a window, and the allowed shortfall. An SLA is a contract with a penalty. 100% is the wrong target.
- **High-cardinality telemetry.** Ask a new question without shipping a new dashboard. Personal data stays out of the event.

## The sources

- ★ [**Systems Performance** — Gregg](../../Books/Performance-Reliability/32-Systems-Performance.md). Second edition, copyright page 2021. The USE method and the profiling discipline carry. Tool invocations date.
- ★ [**Site Reliability Engineering** — Beyer et al.](../../Books/Performance-Reliability/33-Site-Reliability-Engineering.md). The 2016 book. SLIs, SLOs, error budgets (ch. 4), and the four golden signals (ch. 6).
- ★ [**SQL Performance Explained** — Winand](../../Books/Performance-Reliability/30-SQL-Performance-Explained.md). The B-tree index, WHERE, ORDER BY, `SELECT *`, and offset versus seek. English edition, copyright 2012.
- [**Database Internals** — Petrov](../../Books/Performance-Reliability/31-Database-Internals.md). B-trees and LSM-trees under the ORM. You do not minimize read, write, and space amplification together.
- [**Designing Data-Intensive Applications** — Kleppmann](../../Books/Domain-Systems-Design/12-Designing-Data-Intensive-Applications.md). Percentiles and the tail (ch. 1), as the book note states them.
- [**Release It!** — Nygard](../../Books/Domain-Systems-Design/13-Release-It.md). Stability under load, and pool antipatterns. The notes follow 2007.
- [**Observability Engineering** (summary)](../../Books/Performance-Reliability/42-Observability-Engineering.md). Wide events, traces as a shared identity, and the personal-data leak in a high-cardinality field.
- [**PEAA** — Fowler](../../Books/Domain-Systems-Design/11-Patterns-of-Enterprise-Application-Architecture.md). Lazy load and the N+1 query (ch. 3 and ch. 11).
- [**Debugging** — Agans](../../Books/Performance-Reliability/48-Debugging.md). The nine rules for a search. A quiet symptom is not a fix.
- [**How Complex Systems Fail** — Cook](../../Papers/08-How-Complex-Systems-Fail.md). Eighteen observations, 1998. Root cause is the wrong question.

## What the skills encode (operational checklist)

- [ ] New pools, queues, and rate limiters expose utilization **and** saturation (and errors).
- [ ] Nested loops / O(n²) over realistic `n` flagged; data structure choice justified.
- [ ] N+1 and `SELECT *` / missing indexes flagged at the persistence boundary.
- [ ] Latency claims and SLOs use percentiles, not averages alone.
- [ ] New endpoints ship golden signals; alerts page on symptoms, not internal counters.
- [ ] Error budget / SLO defined for user-facing flows when the service is production-shaped.
- [ ] Optimizations without a measured bottleneck → finding (premature optimization).
- [ ] A resource opened on one side of a path and left open on the other is handed to [path review](path-review.md). An N+1 stays a persistence finding.

## Connects to

[Complexity](../code-quality/complexity-and-deep-modules.md) (accidental complexity is often unmeasured work) · [Readable Code](../code-quality/readable-code.md) (clarity before micro-opt) · [Delivery](delivery.md) (SLOs, golden signals, the four keys) · [Distributed](distributed-systems.md) (partial failure, timeouts under load) · [Persistence](persistence.md) (query cost, N+1) · [Concurrency](../code-quality/concurrency.md) (pool saturation, blocked threads) · [Security](../other/security/security-review.md) (DoS as a performance + security boundary).
