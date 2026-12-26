# Security: Thinking Like an Attacker

> **Other · Security.** The adversarial lens: every input is hostile until proven otherwise, design flaws outrank implementation bugs, and the supply chain and the logs are part of the attack surface. **Skill:** [`skills/security-review.md`](../../../../skills/security-review.md) · agent `mithril-security-review` (taint tracing: `mithril-flow`).

## The idea in one paragraph

A normal review asks whether the change works. A security review asks how to make it misbehave, and the named idea is an exploit scenario: who can do what, along which path, and what that costs. The OWASP Top 10 (2021) orders the risks: broken access control first, injection as data treated as code, and cryptographic failures as bad choices rather than exotic math. The mix-up is a bug you can patch versus a design that never drew a trust boundary and has to be rebuilt. The build and the logs are part of the surface. The cost of skipping them is a breach you cannot reconstruct, or a scanner gap you never admitted.

## The arc (how the ideas build)

- **The posture: adversarial, scenario-based.** State what the attacker can do, the path they use, and the impact. "User A fetches user B's orders by changing the path parameter" can be checked and ranked. "This looks unsafe" cannot.
- **Access control first** (A01). Authenticate who is calling. Then authorize this actor, this object, and this action, on the server, on every request, and deny when no rule grants it. IDOR is the common miss. The handler loads a row by an id the client supplied and never checks that this caller owns it.
- **Injection: keep data data** (A03). Use a parameterized query or a prepared statement for a query or a command, and encode output for the context it enters. Do not trust a hand-built escape to rescue a string that was concatenated with tainted input. Flag that string even when you have not yet shown it is exploitable. The [path-review guide](../../systems-design/path-review.md) traces source to sink when you need to show the path is reachable.
- **Crypto is a set of choices** (A02). Use an approved algorithm, real key management, and TLS in transit, and keep secrets out of source and out of logs. Name the wrong choice and the replacement, such as bcrypt or argon2 rather than MD5, and the environment or a secret store rather than the repo. The Twelve-Factor rule that config lives in the environment is a security control here.
- **Design flaws outrank bugs** (A04). In the review, mark where untrusted data enters and which components trust each other, and ask what abuse this feature allows. Prefer defense in depth over a single point of enforcement. A claim that the design is safe because nobody knows about it is a finding. The missing threat model is a design flaw, not a patch.
- **The supply chain is code you run** (A06 and A08). Vulnerable or outdated components, an unpinned version, a missing lockfile, an artifact nobody verified, and a CI step that fetches and runs code across a trust boundary are all part of the change. Review the dependency diff with the rest of the security diff.
- **Detection is a requirement** (A09). Log authentication events, access-control failures, and sensitive operations. Protect the log so the subject of the log cannot quietly rewrite it. Send the alert somewhere a person answers. "We'll add logging later" leaves a breach you cannot see and cannot reconstruct.
- **Verify at depth with ASVS, and multiply with tools.** ASVS turns Top 10 risks into checks you can mark pass or fail, at three assurance levels. The families this review leans on are authentication, session management, access control, validation, cryptography, configuration, and logging. Run SAST, SCA, secrets, and IaC scanners when they are available, and say which did not run. The skill recommends those tools and does not require them, so a gap you do not mention is not a clean result.
- **The eight principles under the checklist** (Saltzer and Schroeder, 1975). The eight are economy of mechanism, fail-safe defaults, complete mediation, open design, separation of privilege, least privilege, least common mechanism, and psychological acceptability. Work factor and compromise recording are discussed in that paper. They are not part of the eight.
- **A clean diff is not a clean binary** (Thompson, 1984). Reading the source cannot prove the toolchain that produced the binary. That limit is why the build belongs in the security diff. The lecture draws the boundary. It is not a catalog of later supply-chain attacks.
- **Bounds and lifetimes are a class of their own** (memory-safety floor). Prefer a memory-safe language for new code, so bounds and object lifetime are not each reviewer's private chore. When the code must stay in C++, the C++ Core Guidelines are the rule set in this library. This bullet is not a language tutorial.
- **Purpose, minimum, retention** (privacy floor). Data about a person needs a purpose, only the data that purpose uses, and an end. This is not legal advice. Encryption and access control do not answer those three questions.

## Key concepts & frameworks

- **Exploit-scenario findings.** Name the capability, the path, and the impact. Take severity from the normalization table, not from an adjective.
- **AuthN is not AuthZ.** Deny by default, and check on the server every time. That triad is why broken access control sits at A01.
- **Taint, from source to sink.** One model covers injection, SSRF, and path traversal. The [path-review guide](../../systems-design/path-review.md) owns the trace.
- **Trust boundaries and abuse cases** (A04). Ask the design questions in the review. A threat model that nobody uses on the change is not the practice.
- **Defense in depth.** Do not leave a single check between the attacker and the data or the action that matters.
- **Supply-chain hygiene** (A08). Pin dependencies, review the lockfile, check artifact integrity, and keep CI privilege small.
- **Security logging** (A09). Cover auth events and sensitive operations. Protect integrity, bound retention, and route the alert to a person.
- **ASVS levels.** Choose verification depth from the application's risk. There are three levels.

## The sources

- ★ [**OWASP Top 10 (2021)**](../../../Standards/01-OWASP-Top-10.md). The risk map and the order of the risks.
- ★ [**OWASP ASVS**](../../../Standards/02-OWASP-ASVS.md). Leveled verification requirements. CWE is the weakness vocabulary under both the Top 10 and ASVS.
- [**The Twelve-Factor App**](../../../Standards/03-The-Twelve-Factor-App.md). Config in the environment, which is the secrets-handling control.
- [**Release It!** — Nygard](../../../Books/Domain-Systems-Design/13-Release-It.md). An unbounded consumer or a chain of waits can exhaust the system. The note follows the 2007 edition. Stability meets security here.
- [**NASA's Power of 10**](../../../Standards/04-NASA-Power-of-10.md). Bounded loops and checked return values. A tight rule set can remove whole classes of defects. It is context, not a web checklist.
- [**The Protection of Information in Computer Systems** — Saltzer & Schroeder](../../../Papers/06-The-Protection-of-Information-in-Computer-Systems.md). The eight principles behind least privilege, deny-by-default, complete mediation, and open design. Work factor and compromise recording sit outside the eight.
- [**Reflections on Trusting Trust** — Thompson](../../../Papers/07-Reflections-on-Trusting-Trust.md). Source review stops at the toolchain you did not read.
- [**Memory safety**](../../../Standards/12-Memory-Safety.md). Bounds, lifetimes, a memory-safe language for new code, and the C++ Core Guidelines when the code stays in C++.
- [**Privacy floor**](../../../Standards/11-Privacy-Floor.md). Purpose, minimization, and retention. Not legal advice.

## What the skill encodes (operational checklist)

- [ ] Every resource access traced for the ownership/authorization check. IDOR is the first question, not the last.
- [ ] Tainted input paths traced to sinks (query, command, HTML, file path, URL). String-built sinks flagged regardless of current reachability.
- [ ] Secrets: none in code, logs, or error messages. Config from the environment. Wrong crypto named with its sanctioned replacement.
- [ ] New features get the two design questions. Where are the trust boundaries, and what is the abuse case?
- [ ] Dependency changes reviewed: pinned, lockfile diffed, advisories checked (SCA when available).
- [ ] Auth events and sensitive operations logged. Log-injection and log-secrecy both checked.
- [ ] Tool coverage stated explicitly. Which SAST, SCA, and secrets scanners ran, which did not, and what that leaves unverified.
- [ ] Findings ship as exploit scenarios with severity normalized to the orchestrator's scale.

## Connects to

[Architecture](../../systems-design/architecture-boundaries-and-resilience.md) (trust boundaries are boundaries; bulkheads limit blast radius) · [Delivery](../../systems-design/delivery.md) (the pipeline is attack surface; A08 lives there) · [Distributed Systems](../../systems-design/distributed-systems.md) (every network hop is a trust decision) · [Gates & Metrics](../verification/gates-and-metrics.md) (the scanners as an enforceable floor) · [Path Review](../../systems-design/path-review.md) (whether this path reaches the sink).
