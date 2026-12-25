---
title: Out of the Tar Pit
authors: Ben Moseley, Peter Marks
year: 2006
category: Paper
focus: Complexity theory, functional-relational programming
---

# Out of the Tar Pit — Moseley & Marks (2006)

A long-form essay (~60 pages) on managing software complexity. Diagnoses the *causes* of complexity and proposes **Functional-Relational Programming (FRP)** as a way to minimize accidental complexity.

## Part I — Diagnosis

### Essential vs. accidental complexity (Brooks)
The essay follows Brooks and then narrows him. Essential complexity is complexity inherent in the users' problem, as the users understand it. Accidental complexity is the rest of what the system contains. Section 7.2.3 names **required accidental complexity**: accidental complexity that the meeting with the world will not let you delete. The move for that residue is to avoid what can be avoided and to separate what cannot. The essay's footnote distances that "separate" from aspect-oriented separation of concerns, so it is also distinct from [EWD 447](10-On-the-Role-of-Scientific-Thought.md).

The closing argument names three parts: essential state, essential logic, and accidental state and control. Feeders are a further component. They turn input into relational assignments. They are not the accidental layer.

### The two main culprits
1. **State** — variables and assignment make programs hard to reason about. Each piece of mutable state multiplies the state space.
2. **Control** — explicit ordering of operations adds dependencies that don't reflect the problem.

### Categories of complexity
- State-derived complexity.
- Control-derived complexity.
- Code-volume complexity (a consequence of the first two).

### Existing approaches and their limits
- **OO** — encapsulates state but doesn't reduce it. Inheritance adds complexity.
- **FP** — referential transparency removes one testing weakness. The modularity tradeoff in section 5.2.4 is separate: state lets a component gain state without every caller changing; a functional framework, for the same addition, adjusts every invoking component so the extra information is carried through. Section 5.2.5 says monads reintroduce a marked stateful sublanguage and have not by themselves produced widespread adoption. Shared data is not the weakness the essay names.
- **Logic programming** — declarative but limited in scope.
- **Pure relational** — declarative for data but not programs.

## Part II — Solution

### Functional-Relational Programming (FRP)
A proposed architecture:
- **Essential state** stored declaratively in a relational form.
- **Accidental state** (caches, intermediate computations) generated functionally from essential state — no mutable storage.
- **Logic** expressed as pure functions of relational data.
- **Performance hints** (indices, caches) separated from the logic, declared metadata.

### Architecture
1. **Essential state** (relational; persistent).
2. **Essential logic** (pure functions over the state).
3. **Accidental state and control**, derived rather than kept as a second source of truth.

Feeders and observers sit beside that cut. Folding them into layer 3 misreads the essay.

### Why this matters even if you don't build FRP
The diagnosis holds even when the solution doesn't fit. Remove state, control, and the volume that follows them when they are not required. Required accidental complexity is separated, not deleted.

## Influence

- **Datomic** (Rich Hickey's database) — explicitly inspired by FRP.
- **Datalog systems** — fit the model.
- **Event sourcing + CQRS** — closely related.
- **APOSD's deep modules** — variation on "minimize accidental complexity."

## Pairs with
- [No Silver Bullet](04-No-Silver-Bullet.md) — essence as the conceptual construct. This essay narrows it to the users' problem.
- [EWD 447](10-On-the-Role-of-Scientific-Thought.md) — a different use of "separate."
- **Designing Data-Intensive Applications** — modern systems-level view of state management.
- Rich Hickey's "Simple Made Easy" talk — same instincts in talk form.
