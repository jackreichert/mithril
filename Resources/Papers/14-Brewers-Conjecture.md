---
title: "Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services"
authors: Seth Gilbert, Nancy Lynch
year: 2002
category: Paper
focus: The CAP conjecture proved for atomic read/write data, including the trivial constructions
---

# Brewer's Conjecture — Gilbert and Lynch (2002)

Seth Gilbert and Nancy Lynch, "Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services." The fetched text is the note on Gilbert's page, <https://www.comp.nus.edu.sg/~gilbert/pubs/BrewersConjecture-SigAct.pdf>. The citation `GL-02` means this note. It does not mean the slogan "pick any two" without the constructions, and it does not mean the consistency menu in the DDIA summary (read-your-writes, monotonic reads, linearizability). Listed for the distributed-systems theme. Skill integration follows.

## What is proved

In the asynchronous network there is no way to tell a lost message from one that is only delayed. The note proves that atomic consistency, availability, and partition tolerance cannot all be guaranteed. In the asynchronous model, any two of the three can be achieved. The constructions include trivial ones. Atomic and partition-tolerant: the system that ignores every request, and also a stronger system that is available when every message is in fact delivered. Available and partition-tolerant with no consistency requirement: the service that returns the initial value for every request. The note also says weaker consistency, such as a web cache, is possible in that pair. Atomic and available: possible when there are no partitions.

Theorem 2 keeps an impossibility after clocks are added as unsynchronized timers and messages are either delivered within a known bound or lost. It is still impossible, in that partially synchronous model, to implement a read/write object that is available and atomically consistent in every execution, including executions in which messages are lost.

## What a timeout is inside this note

In one step of the argument, a process concludes that a message was lost, and the note glosses that conclusion as a timeout. Inside the model, a message is delivered within the bound or it is lost. The timeout is that conclusion. It is not a claim that the request may have run, failed, or still be running. That three-way gloss belongs to other writing. Do not paste it onto this note, and do not paste this note's timeout onto Waldo.

## Pairs with

- [FLP 1985](13-Impossibility-of-Distributed-Consensus.md) — asynchronous consensus with one process death. A different theorem. This note's reference list does not cite it by name.
- [Waldo et al. 1994](02-A-Note-on-Distributed-Computing.md) — partial failure as a reason local and remote objects differ in kind.
- Theme [Distributed systems](../Themes/systems-design/distributed-systems.md). The DDIA consistency menu stays the book note's vocabulary.
