# Concurrency: Shared Memory, Honestly

> **Code quality.** The in-process counterpart to Distributed Systems: what happens when threads, coroutines, and event loops share memory. The bugs that only exist under interleaving never appear in a single-threaded test. **Skill:** [`skills/concurrency.md`](../../../skills/concurrency.md) · agent `mithril-concurrency`.

## The idea in one paragraph

Shared mutable state is where complexity multiplies, because each shared field adds interleavings no test suite lists. Moseley and Marks named that multiplier, and Goetz sorts the bugs into atomicity, visibility, and liveness. The mix-up is a data race with a logic race, and a passing run with a thread-safe program. Prefer not to share, then not to mutate, and only then to put one lock around every access. Async code only changes the spelling: an await is an interleaving point, and blocking the loop is the single-threaded deadlock. Cross-process races belong to Distributed Systems, and database isolation belongs to Persistence.

## The arc (how the ideas build)

- **State is the multiplier** (Moseley & Marks; SICP ch. 3). Every hazard below starts from shared mutable state, so reducing it is step zero. SICP says assignment introduces time, and shared assignment makes the result depend on interleaving unless serializers are added. Those serializers can deadlock. Streams in the same chapter are the functional alternative.
- **The three hazards** (JCiP). A passing single-threaded test does not enumerate interleavings. Atomicity fails on check-then-act and read-modify-write, including `count++`, `containsKey` then `put`, and `get` then `set`. Visibility fails without a happens-before edge, so another thread may never see the write, and the test run cannot reveal that reordering. Liveness fails when two locks are taken in opposite orders, when pool tasks wait on the same pool, or when a lock is held across blocking I/O.
- **The strategy ladder** (JCiP; Bloch, *Effective Java* ch. 11). Reaching for a lock first treats the last resort as the design. The order is confinement, then immutability, then one documented lock around every access to the variable. Bloch's items 80, 81, and 83 prefer executors to raw threads, concurrency utilities to `wait` and `notify`, and a holder idiom to hand-rolled double-checked locking. Item 17 is the immutability step: one state, safe to publish without synchronization.
- **The classic traps have names** (JCiP; Goetz). The same three hazards recur in familiar shapes. An unsynchronized lazy singleton, a `this` that escapes during construction, and a mutable static written from a request path are publication bugs. A `ConcurrentHashMap` makes one call atomic and does not make a two-call sequence atomic. A cache with no bound and no synchronization policy is a liveness problem stored in a field.
- **Async is concurrency with different spelling** (the skill's synthesis). An await does not suspend the hazards. The skill, not a Goetz chapter, treats every `await` as a point where the checked state can change, and an un-awaited promise as a swallowed failure, which is Readable Code's error rule under interleaving. JCiP's GUI chapter says a blocking call on the event thread freezes the interface, and a background thread that then waits on that thread deadlocks. The skill generalizes that stall to other event loops.
- **Non-JVM models share the hazards** (skill § 0.1). A different language does not delete the three hazards. The skill's synthesis names Go channels and handoff, Rust `Send` and `Sync`, JavaScript's event loop and workers, and Python's asyncio and GIL limits as different tools for the same three problems. "It's Go so no races" is false when maps are shared without mutexes.
- **Pools and backpressure** (Nygard, *Release It!*; JCiP ch. 8). A pool can empty, and then new work cannot enter. In the 2007 Release It! note, Blocked Threads is a call with no timeout, and a bulkhead is a separate pool so one dependency cannot take every thread. JCiP chapter 8 is the in-process form: tasks that wait on other tasks in the same bounded pool deadlock, and the queue plus the saturation policy decide the overload. The Architecture guide's bulkheads are that containment at a larger boundary.
- **The DB hand-off** (Kleppmann, DDIA ch. 7). The same read-modify-write shape reappears against the database. A lost update is two clients writing back the same read, and write skew is two legal writes that together break an invariant. Snapshot isolation still allows both, and read committed on the box does not mean the race is gone. Recognize the shape in process, and route isolation levels and offline locks to Persistence.

## Key concepts & frameworks

- **Atomicity / visibility / liveness.** The three-hazard triage every finding sorts into.
- **Happens-before.** The memory model's only visibility promise. No edge, no guarantee. A test run does not reveal the missing edge.
- **The strategy ladder.** Confine, then immutabilize, then synchronize. Reaching for a lock first is a smell.
- **Safe publication.** Another thread may use an object only after it is published safely, through final fields, a volatile, or a lock.
- **One variable, one lock, documented** (`@GuardedBy`). Guarding some access paths is guarding none.
- **Compound actions on concurrent collections.** Thread-safe pieces do not compose into thread-safe sequences.
- **Await means an interleaving point. Never block the loop.** The skill's translation of the classic hazards into async code.
- **Bounded pools, bounded queues.** Liveness at the resource level. JCiP sizes the pool and chooses the queue. Release It! names blocked threads and bulkheads. The note follows the 2007 printing.

## The sources

- ★ [**Java Concurrency in Practice** — Goetz et al.](../../Books/Concurrency/29-Java-Concurrency-in-Practice.md). The anchoring text: hazards, the memory model, safe publication, and the strategy ladder.
- [**Effective Java** — Bloch](../../Books/Language-Specific/22-Effective-Java.md). Chapter 11 is items 78 to 84. Item 17 is immutability as a concurrency strategy. The note covers items 1 to 90 from public guides. There is no local copy.
- [**Out of the Tar Pit** — Moseley & Marks](../../Papers/03-Out-of-the-Tar-Pit.md) and [**SICP** — Abelson & Sussman](../../Books/Language-Specific/24-SICP.md). Chapter 3: why shared assignment is the root cost.
- [**Release It!** — Nygard](../../Books/Domain-Systems-Design/13-Release-It.md). Blocked threads, bulkheads, and fail fast. The note follows the 2007 printing.
- [**Designing Data-Intensive Applications** — Kleppmann](../../Books/Domain-Systems-Design/12-Designing-Data-Intensive-Applications.md). Chapter 7: the same races against the database.
- [**Clean Code** — Martin](../../Books/Canon/01-Clean-Code.md). Chapter 13: keep concurrency-related code small and separate. [**FP Basics** — Martin](../../Articles/Robert-Martin/05-FP-Basics-series.md). Without mutable shared state, the series drops race conditions, deadlocks, and locks.

## What the skill encodes (operational checklist)

- [ ] New shared mutable state is the first finding, not the locking style. Ask confine/immutabilize before reviewing the lock.
- [ ] Read-modify-write and check-then-act on shared state (`++`, `get`-then-`set`, `containsKey`-then-`put`) → atomicity finding, including across `await` points.
- [ ] Every shared variable's *complete* access set guarded by the *same* lock; partial guarding flagged as unguarded.
- [ ] Visibility: shared fields read without synchronization/volatile/atomic are a finding even if "it works." The memory model, not the test run, is the authority.
- [ ] Lazy initialization audited (holder idiom / `Lazy<T>` / once-primitives over hand-rolled double-checked locking).
- [ ] Lock ordering across multiple locks stated; locks never held across blocking I/O or awaits.
- [ ] Pools: bounded, sized deliberately, never submitting to themselves; event loops never blocked.
- [ ] Un-awaited async results and fire-and-forget tasks flagged as swallowed failures.
- [ ] Cross-process races are deferred to `mithril-distributed`, and DB-level isolation to `mithril-persistence`. Name the hand-off.

## Connects to

[Complexity & Deep Modules](complexity-and-deep-modules.md) (state as the root multiplier, and this is its worst case) · [Distributed Systems](../systems-design/distributed-systems.md) (the cross-process counterpart; same shapes, no shared memory) · [Persistence](../systems-design/persistence.md) (the same races replayed against the database) · [Readable Code](readable-code.md) (immutability and side-effect isolation are concurrency tools first).
