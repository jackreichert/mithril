# Path Review: Entry to Sink

> **Systems design.** A reading of one file can miss what the path does between the entry point and the sink. **Skill:** [`skills/flow.md`](../../../skills/flow.md) · agent `mithril-flow`.

## The idea in one paragraph

The problem is a file that looks fine while the path does the wrong thing. The named idea is the path: the entry point, the helpers it calls, and the sink. The flow skill asks three questions and stops. Does untrusted input reach a sink on this path? What does each helper actually return? What is left if the far side succeeds and this side fails? The mix-up is a check that lives off the path, or a name that is not the value. The cost is a sink the file never shows, a caller that treats the wrong id as the right one, or a write that remains after this side fails. The [security guide](../other/security/security-review.md) still owns the exploit. The [persistence guide](persistence.md) still owns the transaction. The [distributed-systems guide](distributed-systems.md) still owns the timeout.

## The arc (how the ideas build)

- **The unit is the path** ([`skills/flow.md`](../../../skills/flow.md)). Start at a changed route, handler, consumer, or job. Trace changed entry points only, at most about ten, and list the rest as untraced. Read every helper on the traced path. A method-by-method dump of the file is a different pass.
- **The sink has to be on this path** (OWASP Top 10, 2021, A03 and A01). Untrusted input is request data, a file, a message, or a third-party response. A sink is SQL, a command, HTML, a file path, a URL, or `eval`. A schema nothing parses, a validator nobody calls, or a comment that asserts safety is not a control. Missing authorization on the loaded object counts, even when the route itself is authenticated. A01's example is changing `/orders/123` to `/orders/124`. The security guide ranks that exploit. This guide only shows whether this path reaches it.
- **Read the helper, not its name** (the skill). A function asked for entity attributes that returns employee ids typechecks, runs, and is wrong. The caller then uses that return as the thing it asked for. The parameter names are not evidence.
- **Name the leftover** (Waldo, November 1994; DDIA ch. 11). Waldo's queue has no request identity. A client that retries after a timeout enqueues the same work more than once. A retried remove can delete a name another client has put back. The report does not say "a timeout is not knowledge." That gloss stays in the distributed-systems guide. DDIA chapter 11 says exactly-once processing is not a magical delivery promise. A retry is safe only when the handler is idempotent, or when the state update and the offset commit share one transaction. Otherwise the retry double-counts. This guide asks for one sentence: the write that already happened, or the retry that will do it again.
- **Hand the other questions off.** Error handling and an N+1 belong to code quality and persistence. Structure belongs to the [architecture guide](architecture-boundaries-and-resilience.md). Name that hand-off and stop.

## Key concepts & frameworks

- **Path.** Entry, steps, sink. A finding without that path is not a finding.
- **On-path control.** A check counts only when this path calls it.
- **Helper return.** The body is the evidence. The name is not.
- **Leftover write.** The far side succeeded, this side failed, and the user can still see the result, or a retry will repeat the write.
- **Cap.** Changed entry points, about ten. The rest stay listed as untraced.

## Tensions worth keeping

- **Security flags the shape. This guide flags the path.** The security guide flags a string-built sink even when reachability is not shown. This guide reports a sink only with the path, at confidence 80 or above. An untraced string stays a security finding. A traced path stays a flow finding.
- **Three different timeout sentences.** Waldo's report says a failed link and a failed far processor look the same, and its queue shows what a retry does. The sentence "executed, failed, or still running" is the distributed guide's gloss, not a sentence in the report. This guide does not inventory timeouts. It names the leftover write or the retry.
- **N+1 and the transaction boundary stay put.** A query per row, and a transaction that is not the use case, are persistence findings. This guide does not restate them.

## The sources

- ★ [**OWASP Top 10 (2021)**](../../Standards/01-OWASP-Top-10.md). A03 is data treated as code. A01 is a caller who can load an object they do not own. The path is this guide's job. The exploit ranking is the security guide's.
- ★ [**A Note on Distributed Computing** — Waldo et al.](../../Papers/02-A-Note-on-Distributed-Computing.md). The queue with no request identity. A retry enqueues twice, or a retried remove deletes someone else's name.
- [**Designing Data-Intensive Applications** — Kleppmann](../../Books/Domain-Systems-Design/12-Designing-Data-Intensive-Applications.md). Chapter 11, as the book note states it. Exactly-once is not a delivery promise. The retry is safe when the handler is idempotent, or when the state update and the offset commit share one transaction.
- [`skills/flow.md`](../../../skills/flow.md). The three questions, the cap, and the rule that a finding needs a path.

## What the skill encodes (operational checklist)

- [ ] Each changed entry point is named. Trace changed entry points only, at most about ten. List the rest as untraced.
- [ ] Sink: untrusted input reaches a SQL, command, HTML, path, URL, or `eval` sink with no check on this path. An off-path validator does not count. Missing authorization on the loaded object counts.
- [ ] Helper: each helper on the path is read. A return the caller treats as the thing it asked for, when the helper returns something else, is a finding.
- [ ] Far side: if the far side succeeds and this side fails, name the write that already happened, or the retry that will do it again. One sentence.
- [ ] A finding includes the path, at least the entry and the sink, and confidence 80 or above. No path means no finding.
- [ ] Error handling, transactions, N+1, and structure are named and handed to code quality, persistence, or architecture. They are not re-judged here.

## Connects to

[Security](../other/security/security-review.md) (the exploit, once the path is shown) · [Distributed Systems](distributed-systems.md) (the timeout and the idempotency key) · [Persistence](persistence.md) (the transaction and the N+1) · [Architecture](architecture-boundaries-and-resilience.md) (structure, noted and left there) · [Performance and Operability](performance-and-operability.md) (cost on one file stays there).
