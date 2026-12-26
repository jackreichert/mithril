# Themes — the concept guides

21 cross-source concept guides that sit **between the per-source summaries and the skills**. (For the one-file horizontal cut — the recurring meta-patterns, the tension map, and the consensus list the tutor teaches from — see [`THEMES.md`](../../THEMES.md); these guides are its per-theme deep dives.) A summary condenses one book; a theme synthesizes the *idea* across every source that touches it — including where the sources disagree; a skill operationalizes the theme into review judgment; the [Constitution](../../CONSTITUTION.md) compresses it into write-time rules; the gates enforce the measurable slice. Themes are the learning on-ramp: read the theme first, then drill into the summaries it cites, then the originals.

Each theme states the idea in one paragraph, walks the arc of how the sources build it, names the real tensions instead of papering over them (this repo's house rule — e.g. Clean Code vs. APOSD on comments), lists its sources from the [master list](../../CS-Best-Practices-Resources.md), and ends with the operational checklist its skill encodes.

The guides are grouped the way the summaries already cluster: **code quality** (the code a person reads and changes), **systems design** (boundaries, data, the network, and running the system), and **other topics** (verification, security, interfaces, practice). The old Tier 1→5 numbers are retired. The table below is the map.

## Code quality

The text of a change: complexity, names and comments, smells and rescue, patterns used on purpose, and in-process shared memory. Summaries: Clean Code, APOSD, Code Complete, Refactoring, Feathers, Tidy First?, GoF, Effective Java, Java Concurrency in Practice.

| Guide | Skill it grounds |
|-------|------------------|
| [Complexity and deep modules](code-quality/complexity-and-deep-modules.md) | `code-quality`, `architecture` |
| [Readable code](code-quality/readable-code.md) | `code-quality` |
| [Smells, refactoring, and legacy rescue](code-quality/smells-refactoring-and-legacy.md) | `refactor` |
| [Design patterns, with restraint](code-quality/design-patterns.md) | `patterns` (folded into `code-quality`) |
| [Concurrency: shared memory](code-quality/concurrency.md) | `concurrency` |

In-process concurrency sits here because the hazard is shared memory in one address space. The cross-process half is under systems design.

## Systems design

How the running system is cut, stored, called, released, and watched. Summaries: Clean Architecture, DDD, Implementing DDD, PEAA, DDIA, Release It!, Building Microservices, Enterprise Integration Patterns, Continuous Delivery, Twelve-Factor, SRE, Systems Performance, SQL Performance Explained, Database Internals.

| Guide | Skill it grounds |
|-------|------------------|
| [Architecture: dependencies, boundaries, and resilience](systems-design/architecture-boundaries-and-resilience.md) | `architecture` |
| [Domain-driven design and Conway's law](systems-design/domain-and-conway.md) | `architecture` |
| [Distributed systems](systems-design/distributed-systems.md) | `distributed` |
| [Persistence](systems-design/persistence.md) | `persistence` |
| [Delivery](systems-design/delivery.md) | `delivery` |
| [Performance and operability](systems-design/performance-and-operability.md) | `code-quality`, `observability`, `persistence`, `delivery` |
| [Path review: entry to sink](systems-design/path-review.md) | `flow` |

## Other topics

### Verification

Whether a change is specified, tested, reviewed, and measured. Summaries: Beck, GOOS, Osherove, xUnit Test Patterns, Khorikov, Specification by Example, Google's review guide, QuickCheck (listed; skill integration follows).

| Guide | Skill it grounds |
|-------|------------------|
| [Test-first: TDD as design](other/verification/test-first.md) | `test-quality` |
| [Test quality](other/verification/test-quality.md) | `test-quality` |
| [Specification by example](other/verification/specification-by-example.md) | `test-quality`, `review` |
| [Code review](other/verification/code-review.md) | `review` |
| [Gates and metrics](other/verification/gates-and-metrics.md) | `gates` |

### Security

Thinking like an attacker, from the standards notes and the design books. Summaries: OWASP Top 10, ASVS, Shostack, Building Secure and Reliable Systems, Saltzer and Schroeder, Thompson.

| Guide | Skill it grounds |
|-------|------------------|
| [Security review](other/security/security-review.md) | `security-review` |

### Interfaces

What a person can perceive, operate, and understand. Summaries: WCAG 2.2, Don't Make Me Think, Rocket Surgery Made Easy, The Design of Everyday Things (1988/1990 paperback; the later signifier split is not in that note).

| Guide | Skill it grounds |
|-------|------------------|
| [Accessibility](other/interfaces/accessibility.md) | `accessibility` |
| [Usability and user testing](other/interfaces/usability.md) | `usability` |

### Practice

The habits that make the other guides land: estimates, commitments, and the two hats. Summaries: The Clean Coder, The Mythical Man-Month, The Pragmatic Programmer.

| Guide | Skill it grounds |
|-------|------------------|
| [The professional's discipline](other/practice/professionals-discipline.md) | `process` (retired; the habits live in the Constitution and `review`) |

[Path review](systems-design/path-review.md) is the guide for `mithril-flow`. It asks three questions on the path from a changed entry point to its sink. Security, distributed systems, persistence, and performance still own the exploit, the timeout, the transaction, and the cost.

## How this layer relates to the rest

```
CS-Best-Practices-Resources.md      the master inventory (what exists, who owns which idea)
  └── Resources/{Books,Articles,Papers,Standards}/   one summary per source (condense)
      └── Resources/Themes/                        21 concept guides (synthesize across sources)  ← you are here
            ├── code-quality/
            ├── systems-design/
            └── other/{verification,security,interfaces,practice}/
              └── skills/                            runtime prompts (operationalize for review)
                    ├── CONSTITUTION.md               write-time rules (prevent)
                    └── skills/gates.md + hooks/      measured thresholds (enforce)
```
