---
title: Database Internals
author: Alex Petrov
year: 2019
category: Performance-Reliability
focus: Storage engines, B-trees/LSM-trees, WAL, distributed consensus, replication
---

# Database Internals — Alex Petrov (2019)

Local copy: none. This note is from public chapter guides, not a local book.

The book is about the two places databases actually differ: how a storage engine lays bytes on a disk, and how a distributed system agrees on what those bytes are. It is a map of mechanisms, not a manual for operating one product and not a query-planner book. The author's own overview of the split is the right frame: in-place structures such as B-trees, then immutable log-structured storage, then the distributed problems those engines sit inside.

## Part I — Storage engines

### Ch 1 — Introduction and Overview

A database is a stack: a way for clients to talk to it, a way to parse and plan work, an execution engine, and a storage engine that actually keeps data. Most arguments about "which database" are arguments about the storage engine and about whether the system is built to live in memory or on disk, in rows or in columns. Row layout favors reading and writing a whole record together. Column layout favors scanning one attribute across many records. Data files hold the records. Index files hold a way to find them, and a primary index can be an extra hop rather than the record itself. Students treat the SQL dialect as the architecture. The mix-up is between a language you type and the on-disk choices that decide cost, durability, and failure. The consequence of ignoring the engine is a query you cannot explain when it gets slow or when a crash loses the last writes.

### Ch 2 — B-Tree Basics

A binary tree is a poor shape for a disk. Each comparison is likely a new page, and the tree is deep. A B-tree puts many keys in one node so one disk read fans out widely, and the tree stays short. The branching factor is the design. Nodes are sized to match the unit the storage layer actually reads and writes. Students say "index" as if every index were this structure, or they picture a binary search tree and then mis-predict the cost of a range. The mix-up is between a search that halves the remaining keys in memory and a search that pays for a page. The consequence of the wrong mental model is an index you expect to be cheap at a million rows because logarithms are small, without counting how wide a page is or what a split will do later.

### Ch 3 — File Formats

The page is not a bucket of records dumped in order. Slotted pages, offsets, variable-length encodings, and checksums decide how a record is found inside a page, how much space an update wastes, and how you notice that the page is garbage. Binary layout is the product. A format that cannot be versioned cannot be migrated. Students think of durability as "we called commit" and of corruption as a rare disk myth. The mix-up is between a logical row and the bytes that must be read back correctly after a crash or a partial write. The consequence of an unversioned, unchecked layout is a file you cannot evolve and a silent wrong answer when a bit flips. Checksums do not repair the page. They stop you from trusting it.

### Ch 4 — Implementing B-Trees

The textbook picture breaks at the mutations. Inserts split pages. Deletes merge or rebalance them. Sibling pointers, right-biased splits, and bulk loading exist because the naive split is not how a real tree stays balanced and concurrent. B-link trees, fence keys, and latch coupling are answers to "two operations are in the tree at once." Students implement the search path and treat split and merge as edge cases to test later. The edge cases are the implementation. The mix-up is between the lookup, which is easy to demo, and the structural modification, which is where corruption and deadlocks live. The consequence of an under-tested split is a tree that reads correctly in the demo and loses or duplicates keys under the first concurrent write load.

### Ch 5 — Transaction Processing and Recovery

Transactions are the promise that a crash and a concurrent session will not invent a state the application never wrote. The buffer pool decides when a dirty page may reach disk. Write-ahead logging says the log of a change hits durable storage before the page does. Steal and force policies are the combinations of "may I write a dirty page early?" and "must I write it at commit?" Recovery protocols in the ARIES family redo what the log says happened and undo what did not commit. Concurrency control — locking, multi-version reads, optimistic checks — is how isolation is approximated, and the anomalies you can still see are the isolation level. Students equate a transaction with a lock, or durability with a successful return from commit before the log is forced. The consequence of a misunderstood force policy is committed data that does not survive the process.

### Ch 6 — B-Tree Variants

"B-tree" is a family. Copy-on-write trees avoid updating a page in place, which simplifies some crash stories and changes write amplification. Lazy trees buffer updates so a hot page is not rewritten for every change. Other variants trade latch-free concurrency, write patterns that suit SSDs, or extra indirection. Each one moves cost between writes, reads, space, and the complexity of recovery. Students adopt the variant they last read about because it is lock-free or because a well-known engine uses it. The mix-up is between a property the variant was built to buy and a general upgrade to "the B-tree." The consequence of a fashion pick is a write amplification or a read amplification you did not measure, on a workload that wanted the other one.

### Ch 7 — Log-Structured Storage

A log-structured engine takes writes in memory, flushes immutable sorted runs, and merges those runs in the background. Reads may have to look in several places, so filters and indexes exist to skip runs that cannot contain the key. Deletes are often a later write that says the key is gone, which means space returns only when a merge drops that marker. The design trades write simplicity and sequential I/O for read amplification, write amplification during merges, and space amplification from old versions. You do not get to minimize all three. Students treat an LSM as "a faster B-tree" or treat a tombstone as an immediate delete. The consequence of the first is a read-heavy workload that pays the merge tax for no benefit. The consequence of the second is disk that fills with keys the application believes it removed.

## Part II — Distributed systems

### Ch 8 — Introduction and Overview

Distribution adds failures a single machine does not have. Processes run at the same time without a shared clock you can trust. Messages are delayed, reordered, or lost. A node that is silent may be dead or slow, and you cannot always tell. The fallacies of distributed computing are the local intuitions that break: the network is not reliable, latency is not zero, bandwidth is not infinite, and the topology will change. Models of synchrony say what you are assuming when you put a number in a timeout. Students debug a cluster with the expectations of a multithreaded process on one box. The mix-up is between a lock in shared memory and a message that may still be in flight. The consequence is a protocol that is correct only on a quiet local network, which is the environment where you tested it.

### Ch 9 — Failure Detection

A detector does not know that a process is dead. It suspects, because a heartbeat did not arrive before a threshold, or because an adaptive detector such as a phi-accrual estimate says the silence is unlikely. Timeouts that are too short declare a live node dead and trigger needless failover. Timeouts that are too long keep sending work to a node that is gone. Gossip spreads suspicion without a single watcher. Completeness (you eventually suspect a dead node) and accuracy (you do not suspect a live one) are in tension. Students treat a failed health check as a fact about the process. The mix-up is between absence of a message and knowledge of a crash. The consequence of acting on a suspicion as if it were knowledge is a failover storm, or a split in which two nodes both believe they are the only survivor.

### Ch 10 — Leader Election

Many algorithms are simpler if one node is allowed to coordinate. Election is how a group picks that node after a failure. Bully-style and ring-style algorithms are the teaching examples. A leader is also a bottleneck and a thing you must replace quickly, and an election that can succeed on both sides of a partition gives you two leaders. Stable leadership matters for throughput because every election is a pause and a risk. Students elect a leader with the smallest node id and no term, epoch, or fencing token. The mix-up is between "someone is in charge" and "everyone agrees who is in charge, and the old leader cannot still act." The consequence of the missing fence is split brain: two coordinators, both honestly elected by the nodes they can still see.

### Ch 11 — Replication and Consistency

Replication copies data so a node can fail or so a read can be served closer to the client. It does not by itself say what a read is allowed to return. Linearizability, sequential consistency, causal consistency, and eventual consistency are different promises about that return value. Quorums overlap readers and writers so a read sees a write. Session guarantees such as read-your-writes are weaker promises that still matter to a single client. CAP says a partition forces a choice between a strong answer and an always-available answer. PACELC adds that the same trade exists when the system is healthy, as latency. Students say the database is "consistent" because it is replicated. The consequence of the loose word is a read that returns a stale value the application treats as a decision.

### Ch 12 — Anti-Entropy and Dissemination

If you accepted a weaker consistency, replicas will diverge, and something has to push them back together. Read repair fixes a replica that served a stale value when a newer one was seen. Hinted handoff remembers a write for a node that was down. Merkle trees compare large data sets by comparing hashes of ranges, so you do not ship every byte to find the difference. Gossip and epidemic protocols spread state without a central broadcaster, at the cost of a bound on how stale a rumor can be. Students turn on replication and do not ask how a node that was gone for an hour catches up, or they assume a quorum write means every replica is current. The consequence of no anti-entropy is a replica that rejoins and serves ancient data forever, because nothing is responsible for noticing.

### Ch 13 — Distributed Transactions

A transaction on one machine has a single log. A transaction across machines needs a way for all of them to commit or all of them to abort. Two-phase commit does that and can block if the coordinator fails at the wrong moment. Three-phase commit tries to reduce that window and adds its own assumptions. Later designs change the problem: a deterministic order so participants do not have to negotiate (Calvin-style), clocks with uncertainty bounds (Spanner-style), or a percolator-style use of a store's own transactions as the building block. Partitioning decides which nodes are even in the vote. Students put a two-phase commit in because the name says "atomic." The mix-up is between atomicity when everyone is up and atomicity when the coordinator is the failure. The consequence is a system that waits forever for a decision no survivor is allowed to make.

### Ch 14 — Consensus

Consensus is how a set of processes agree on a value, or on a sequence of values, despite failures. Atomic broadcast is the sequence version: everyone applies the same log. Paxos is the classic core, and Multi-Paxos, Fast Paxos, and EPaxos are responses to the cost of the single decision. ZooKeeper's Zab and Raft are protocols engineers actually implement, Raft in particular because it is built to be understood and to keep a stable leader. Virtual synchrony is a related way to think about groups that see the same membership changes. Students reimplement "a simplified Raft" for a critical feature, or they use a consensus library without knowing what happens when a minority is partitioned. The consequence of a homemade core is a bug in the one component whose bug is a split history. The consequence of ignoring the deployment rules is a cluster that is safe on paper and unavailable because the quorum was placed in one failure domain.

## Why it belongs in Mithril

- **Persistence:** page layout, WAL, and the read/write/space trade are why a query has the cost it has.
- **Distributed:** detection, election, replication, and consensus are different problems that get collapsed into "the cluster."
- **Limits:** this is a survey of mechanisms. It is not the operator's manual for one engine, and it is not a substitute for measuring your workload.

## Sources read

- https://www.databass.dev/
- https://www.oreilly.com/library/view/database-internals/9781492040330/
- https://www.oreilly.co.jp/books/9784873119540/index.html
- https://www.schweitzer-online.de/ebook/Petrov/Database-Internals/9781492040309/A53060283/
