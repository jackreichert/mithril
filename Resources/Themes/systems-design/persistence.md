# Persistence: The Data Layer

> **Systems design.** The pattern catalog between domain and database: which domain-logic style to build on, how objects and rows map without lying to each other, where transactions begin and end, and the resource discipline underneath it all. **Skill:** [`skills/persistence.md`](../../../skills/persistence.md) · agent `mithril-persistence` (lifecycle tracing: `mithril-flow`).

## The idea in one paragraph

Most ORM pain starts when a team picks a mapping tool before it picks a domain-logic pattern, then fights that choice forever. PEAA puts the decision in order. First choose transaction script, domain model, or table module. Then choose active record or data mapper. The mix-up is a package of transaction scripts called a domain model because the classes are nouns, or a service layer that holds the rules while the domain objects are only getters. This guide calls that mismatch an anemic domain model. Lazy load's bill arrives as an N+1 query, and a short database transaction cannot cover the minutes a user spends thinking. Connections and cursors still leak when close is left to a finalizer.

## The arc (how the ideas build)

- **Domain logic first, mapping second** (PEAA ch. 2). The first choice is transaction script, domain model, or table module. Complex rules copied across scripts are shotgun surgery at the data layer, and a domain model for a handful of straight-line updates is ceremony. The [domain guide](domain-and-conway.md) is the domain-model case, where the rules are complex enough to pay for the mapping. The anemic mismatch is transaction scripts wearing noun-shaped classes, or a service layer that holds the rules while the domain model is only getters.
- **Active Record vs. Data Mapper** (PEAA ch. 10). Active record welds the domain object to its row. That is right for simple CRUD, and it becomes a trap once inheritance, graphs, or tests without a database show up. Data mapper keeps SQL out of the domain, which is the extra machinery a rich model needs, and it is the shape at the core of Hibernate and EF. Choose from the domain-logic decision, not from fashion.
- **The behavioral trio** (PEAA ch. 11). A unit of work records creates, changes, and deletes, then flushes them once. An identity map returns one in-memory instance per row in the session, so two objects for one row cannot split an edit. Lazy load has four flavors: lazy initialization, virtual proxy, value holder, and ghost. Both the unit of work and the identity map live inside one request or one business transaction.
- **N+1, the emblematic finding.** A loop that touches a lazy association issues a query per iteration. Ten rows in development hide it. Ten thousand rows in production do not. The fix is a fetch plan on the query you already know you need, and any query inside a loop, explicit or ORM-implicit, has to justify itself.
- **Repository and Query Object** (PEAA ch. 13; Evans). The domain sees a collection, such as the overdue orders for a customer, and query construction lives behind that seam. Criteria or SQL in a domain service is the [architecture guide's](architecture-boundaries-and-resilience.md) layering violation at the data edge. A repository that returns a half-hydrated object leaks the mapping instead.
- **Transactions: short, deliberate, isolation-aware** (PEAA ch. 5; DDIA ch. 7). The boundary is a use case, one aggregate in the [domain guide's](domain-and-conway.md) terms, and the database transaction stays short. Read committed still lets the same read change. Snapshot isolation, often mislabeled repeatable read, still allows lost updates and write skew: two legal writes that together break an invariant. Serializable removes those races, and "read committed" on the box does not mean the race is gone.
- **Concurrency across think-time** (PEAA offline concurrency, ch. 16). Optimistic offline lock is the default: a version checked when the user saves, for an edit that lasts minutes. Pessimistic offline lock reserves the record first, when conflicts are common and a merge would hurt. Coarse-grained lock holds one version for the group, typically an aggregate. A read-modify-write with no version check silently loses the other update.
- **Resources leak by default** (Bloch items 7-9). Item 7 is a forgotten reference that keeps an object alive, such as an array slot or a cache with no eviction. A finalizer is not a prompt destructor, so try-with-resources closes an `AutoCloseable` even when the body throws (items 8 and 9). Connections, statements, and cursors need that close. C# `using` and a Python context manager are this guide's name for the same shape.
- **Schema evolves by expand-contract** (*Continuous Delivery* ch. 12; the [delivery guide](delivery.md); *Refactoring Databases*). A database refactoring preserves behavior for every client while both shapes exist and stay in sync. Expand first, deploy the new code, and contract only after the other readers have moved. A change that alters results is a transformation, and migrations live in version control. Do not drop the old shape while another reader remains.

## Key concepts & frameworks

- **Transaction Script / Domain Model / Table Module.** The first decision. The anemic model is the classic mismatch: noun-shaped scripts, or rules parked in the service layer.
- **Active Record and Data Mapper.** Coupling versus mapping cost, chosen from the domain-logic pattern.
- **Unit of Work, Identity Map, Lazy Load.** The ORM's behavioral core. Each one lives inside one business transaction, and lazy load is the one that surprises you in a loop.
- **N+1.** A query per element. The fetch strategy is a per-use-case choice.
- **Repository + Query Object.** Collection semantics as the domain-facing seam. The query object stays behind it.
- **Isolation as a menu of anomalies.** Read committed still lets a read change. Snapshot isolation is often mislabeled repeatable read and still allows write skew. Serializable removes those races.
- **Optimistic / Pessimistic / Coarse-Grained Offline Locks.** Correctness across user think-time.
- **Deterministic resource release.** Item 7 is a forgotten reference. Items 8 and 9 are how you close a connection, statement, or cursor.

## The sources

- ★ [**Patterns of Enterprise Application Architecture** — Fowler](../../Books/Domain-Systems-Design/11-Patterns-of-Enterprise-Application-Architecture.md). Chs. 2-3, 5, 10-11, plus offline concurrency (ch. 16) and inheritance mapping: single table, class table, and concrete table.
- [**Designing Data-Intensive Applications** — Kleppmann](../../Books/Domain-Systems-Design/12-Designing-Data-Intensive-Applications.md). Chs. 2-3 and 7, as the book note states them: data models, storage engines, and what transactions guarantee.
- [**Domain-Driven Design** — Evans](../../Books/Domain-Systems-Design/10-Domain-Driven-Design.md). Repositories and aggregate-shaped consistency.
- [**Effective Java** — Bloch](../../Books/Language-Specific/22-Effective-Java.md). Items 7-9. Item 7 is obsolete references. Items 8 and 9 are explicit close, preferably try-with-resources.
- [**Continuous Delivery** — Humble & Farley](../../Books/Engineering-Culture-Process/19-Continuous-Delivery.md). Ch. 12: expand, then contract.
- [**Refactoring Databases** — Ambler & Sadalage](../../Books/Canon/47-Refactoring-Databases.md). A refactoring preserves behavior across a transition window. A change that alters results is a transformation.

## What the skill encodes (operational checklist)

- [ ] Name the domain-logic pattern in play and flag mismatches (anemic domain model; complex invariants duplicated across transaction scripts).
- [ ] Queries inside loops, explicit or ORM-lazy, are N+1 findings. Prescribe the fetch strategy, not just "eager load."
- [ ] Transaction boundaries = use cases: scattered saves mid-logic, or transactions spanning user interaction, are findings.
- [ ] Isolation assumptions audited against the connection's actual level; write-skew-shaped logic (check-then-act on two rows) called out at snapshot isolation.
- [ ] Read-modify-write across think-time requires a version check (optimistic offline lock). Its absence is a silent-lost-update finding.
- [ ] Query construction (criteria, SQL fragments) in domain code → repository/query-object seam finding.
- [ ] Every connection/statement/cursor acquired in a deterministic-release scope; leaks are Critical in request paths.
- [ ] Migrations reviewed under the [delivery guide's](delivery.md) expand-contract rules; ORM-generated schema drift flagged.

## Connects to

[DDD & Conway's Law](domain-and-conway.md) (aggregates and repositories are the domain half of this contract) · [Distributed Systems](distributed-systems.md) (what happens to these guarantees across partitions) · [Delivery](delivery.md) (expand-contract as the schema's release process) · [Architecture](architecture-boundaries-and-resilience.md) (the data source layer, kept in its layer) · [Path Review](path-review.md) (the write left behind on a path; the transaction stays here).
