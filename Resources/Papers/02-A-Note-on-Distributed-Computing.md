---
title: A Note on Distributed Computing
authors: Jim Waldo, Geoff Wyant, Ann Wollrath, Sam Kendall (Sun Microsystems)
year: 1994
category: Paper
focus: Why distributed objects ≠ local objects
---

# A Note on Distributed Computing — Waldo et al. (Sun, November 1994)

Sun Microsystems Laboratories Technical Report SMLI TR-94-29. A note, not a postmortem. The thesis stands: local computing and distributed computing are not the same kind of thing, and a model that hides the seam is the mistake. The report discusses systems then trying to unify the models, including CORBA, Arjuna, Emerald, Clouds, and OLE. Spring and Clouds appear as different address spaces on one machine. The report does not name RMI, DCOM, SOAP, or Enterprise JavaBeans, and it does not narrate their later history.

## The thesis

> Local computing and distributed computing are *not* fundamentally the same kind of thing.

The seam has to stay visible. A local object with a remote transport underneath is the design the note rejects.

## The four differences, ranked as the report ranks them

### Latency, obvious and least fundamental
A remote call is vastly slower than a local one, and the gap is variable. The report calls latency the most obvious difference and, in many ways, the least fundamental. It is enough to make a transparent remote call a performance bug. It is not what makes the two models impossible to unify.

### Memory access
Pointers in a local address space are not valid in another, remote, address space. Copies and marshalling are the cost. The report treats this as real and as less decisive than the next two.

### Partial failure
On one machine, failure is either total for the entities working together, or detectable by some central resource allocator. A coresident function may fail to complete normally, but it does complete. Across a network, the failure of a link is indistinguishable from the failure of the processor on the other side of that link. The caller can be left not knowing whether the remote work ran.

The report's concrete cases use a queue interface with no request identity. A client that retries after timeouts enqueues the same work more than once. A retried remove can delete a name another client has put back. The report does not say "a timeout is not knowledge," and it does not list the three outcomes executed, failed, and still running. Those sentences are this library's gloss. They live in [Theme 15](../Themes/systems-design/distributed-systems.md), labeled as a gloss.

Section 8 draws a boundary inside one machine. When different address spaces share one resource manager, the partial failure and the indeterminacy it brings can be avoided. That limit stays in the note. It does not make a network hop look local.

### Concurrency
Together with partial failure, concurrency is what the report says makes unifying the local and remote models impossible. There is no single lock that covers both sides of the link.

## What later practice took from the thesis

Systems that keep the seam visible (this library's examples include gRPC and Thrift) match the note's prescription. That match is a later observation. Resilience patterns — timeouts, circuit breakers, idempotency — are the operational reading in *Release It!* and in the DDIA summary. [DDIA chapter 8](../Books/Domain-Systems-Design/12-Designing-Data-Intensive-Applications.md), as this library states it, is that book note's paraphrase. The 2026 reading pass did not re-fetch the chapter.

The Law of Leaky Abstractions is a separate essay. Cite it for leaks. Cite this report for the seam. The fetched text of the essay was not found to name Waldo.

## Pairs with
- [Lamport 1978](12-Time-Clocks-and-the-Ordering-of-Events.md) — happened-before, and the pause-versus-failure sentence. Not this seam.
- [FLP 1985](13-Impossibility-of-Distributed-Consensus.md) — one unannounced death in a completely asynchronous model.
- [Gilbert and Lynch 2002](14-Brewers-Conjecture.md) — atomic data under partition. Their timeout means a lost message, not this note's indeterminacy.
- **Designing Data-Intensive Applications** — the book note's account of the troubles, replication, and consensus.
- *Release It!* — operational realization.
- **Patterns of Distributed Systems** (Unmesh Joshi) — modern catalog.
