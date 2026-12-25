---
title: Time, Clocks, and the Ordering of Events in a Distributed System
author: Leslie Lamport
year: 1978
category: Paper
focus: Happened-before as a partial order; the clock condition runs one way
---

# Time, Clocks, and the Ordering of Events — Lamport (CACM, July 1978)

Communications of the ACM, July 1978. Author PDF: <https://lamport.azurewebsites.net/pubs/time-clocks.pdf>. The citation `LAMP-78` means this paper's definition of order. It does not mean "use logical clocks instead of wall clocks" as a slogan, and it does not mean a consensus protocol. Listed for the distributed-systems theme. Skill integration follows.

## The relation

"Happened before" is a partial order on events in a distributed system. The paper defines it as the smallest relation such that: if two events are in the same process and one comes first in that process, the earlier happened before the later; the sending of a message happened before the receipt of that same message; and the relation is transitive. Two distinct events are concurrent when neither happened before the other. The relation is irreflexive. It is not defined from a physical clock.

A system of logical clocks numbers events so that the Clock Condition holds: if a happened before b, then the clock of a is less than the clock of b. The converse is not part of the condition. Requiring the converse would force concurrent events to share a timestamp, and the paper says that cannot be expected. A logical clock can be used to extend the partial order to a total order. That total order is an extension one chooses. It is not the happened-before relation itself.

## Failure, in one sentence

The paper sets the failure problem aside and then states the limit this theme needs: without physical time, there is no way to distinguish a failed process from one that is pausing between events. A user calls a system crashed because the wait has been too long. That sentence is not a timeout policy, and it is not Waldo's partial-failure section.

## Pairs with

- [Waldo et al. 1994](02-A-Note-on-Distributed-Computing.md) — the seam between local and remote. This paper is the order relation, not that seam.
- [FLP 1985](13-Impossibility-of-Distributed-Consensus.md) — what asynchrony does to consensus. Lamport 1978 does not prove that result.
- Theme [Distributed systems](../Themes/systems-design/distributed-systems.md).
