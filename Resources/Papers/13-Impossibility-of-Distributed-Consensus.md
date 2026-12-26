---
title: Impossibility of Distributed Consensus with One Faulty Process
authors: Michael J. Fischer, Nancy A. Lynch, Michael S. Paterson
year: 1985
category: Paper
focus: No completely asynchronous consensus protocol tolerates one unannounced process death
---

# Impossibility of Distributed Consensus — Fischer, Lynch, Paterson (JACM, 1985)

Journal of the ACM, Vol. 32, No. 2 (April 1985), pp. 374–382. The citation `FLP-85` means this theorem and its model. It does not mean "consensus is impossible." Listed for the distributed-systems theme. Skill integration follows.

## The model the theorem uses

Processing is completely asynchronous. There is no assumption about relative process speeds or about how long a message takes. Processes do not have synchronized clocks, so a protocol that uses timeouts is outside the model. The message system is reliable: it delivers every message correctly and exactly once. Byzantine faults are excluded. A process cannot tell whether another has died or is only running very slowly.

Under those assumptions, no completely asynchronous consensus protocol can tolerate even a single unannounced process death. The consensus problem in the proof is weak. Each process starts with a bit. Nonfaulty processes that decide must agree. Some process eventually decides. The stopping of one process at the wrong moment is enough to keep a protocol from reaching agreement.

## The boundary the conclusion draws

The conclusion says a natural fault-tolerant cooperation problem cannot be solved in a totally asynchronous model. It then says these results do not show that such problems cannot be solved in practice. They ask for models with more realistic timing assumptions, and for solution requirements that are less strict. Termination with probability 1 is the example the conclusion gives.

Theorem 2 is the positive edge in the same paper. There is a partially correct consensus protocol in which every nonfaulty process reaches a decision, provided no process dies during the execution and a strict majority of the processes are alive at the start. "Partially correct" is the paper's word. Do not drop it.

## Pairs with

- [Lamport 1978](12-Time-Clocks-and-the-Ordering-of-Events.md) — order without physical time. The pause-versus-failure sentence there is a relative of this model's "dead or just slow," and it is not this theorem.
- [Gilbert and Lynch 2002](14-Brewers-Conjecture.md) — a different impossibility, about atomic shared data. The 2002 note's reference list, as fetched, does not cite this paper by name.
- Theme [Distributed systems](../Themes/systems-design/distributed-systems.md).
