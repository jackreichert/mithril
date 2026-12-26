# CS Best Practices — Resource Library

One file per resource from [`CS-Best-Practices-Resources.md`](../CS-Best-Practices-Resources.md). Each file is a focused summary written for this framework; books include chapter-level breakdowns where relevant.

## Layout

```
Resources/
├── Books/
│   ├── Canon/                         # Foundational construction & design
│   ├── Clean-Architecture-Trilogy/    # Uncle Bob's architecture & professionalism
│   ├── Domain-Systems-Design/         # DDD, enterprise, distributed systems
│   ├── Testing/                       # TDD, unit testing, test patterns
│   ├── Engineering-Culture-Process/   # Scale, delivery, team dynamics, DORA, Team Topologies
│   ├── Language-Specific/             # Java, readability, foundational CS
│   ├── Concurrency/                   # Shared-memory concurrency
│   ├── Functional/                    # FP discipline and functional domain modeling
│   ├── Security/                      # Security and threat modeling
│   ├── Performance-Reliability/       # Query cost, storage engines, SRE, debugging
│   └── Usability/                     # Task clarity and interaction models
├── Articles/
│   ├── Martin-Fowler/                 # martinfowler.com / refactoring.com
│   ├── Robert-Martin/                 # blog.cleancoder.com
│   ├── Joel-Spolsky/                  # joelonsoftware.com
│   ├── Jon-Skeet/                     # codeblog.jonskeet.uk
│   ├── Google-Engineering/            # google.github.io/eng-practices
│   ├── Bach-Bolton/                   # satisfice.com (exploratory testing)
│   └── Anthropic/                     # anthropic.com/engineering (agent and evaluator design)
├── Standards/                         # OWASP, 12-Factor, NASA Power of 10, style guides, supply chain, WCAG, privacy, memory safety
├── Papers/                            # Parnas, Waldo, Moseley/Marks, Brooks, Bacchelli/Bird, Saltzer/Schroeder, Thompson, Cook, QuickCheck, EWD 447, Simon, Lamport, FLP, Gilbert & Lynch, Garlan & Shaw, Fielding & Taylor, Kruchten, Sadowski et al.
├── Themes/                            # 20 concept guides: code-quality/, systems-design/, other/
└── Originals/
    ├── README.md                      # Canonical URLs for open-licensed sources
    ├── Citations/                     # URLs / ISBNs / DOIs for copyrighted material
    └── local/                         # Gitignored private PDFs. Not in the repo.
```

## How to use

- **Learning on-ramp**: start with [`Themes/`](Themes/README.md) — 20 concept guides, grouped as code quality, systems design, and other topics, that synthesize the summaries across sources (with the tensions named), each ending in the checklist its skill encodes. Read the theme, then drill into the summaries it cites.
- **Skill synthesis**: cross-reference summaries against `/mithril` agent prompts.
- **Onboarding**: jump into a single resource without reading the whole book.
- **Concept lookup**: see [`../CS-Best-Practices-Resources.md`](../CS-Best-Practices-Resources.md) for which resource owns which idea.
- **Cross-cutting themes**: see [`../THEMES.md`](../THEMES.md) for the horizontal cut — the ideas that recur across many sources, where they converge, and where the canon openly disagrees with itself.
- **Read the originals**: [`Originals/README.md`](Originals/README.md) has canonical URLs for the open-licensed sources (OWASP, 12-Factor, Google Eng Practices, style guides, PEP 8). [`Originals/Citations/`](Originals/Citations/) has URLs/ISBNs/DOIs for copyrighted material.

## Short-id citation index

Skill text cites sources by these ids so long citations stay out of the prompts. Paths are relative to `Resources/`.

| Id | Source | Summary |
|----|--------|---------|
| `CC2-8` | Code Complete, Ch 8 Defensive Programming | `Books/Canon/02-Code-Complete.md` |
| `BSRS-5/8` | Building Secure and Reliable Systems, Ch 5 Least Privilege and Ch 8 Design for Resilience | `Books/Security/39-Building-Secure-and-Reliable-Systems.md` |
| `PP-2` | The Pragmatic Programmer, Ch 2 A Pragmatic Approach (DRY) | `Books/Canon/03-The-Pragmatic-Programmer.md` |
| `PP-4` | The Pragmatic Programmer, Ch 4 Pragmatic Paranoia (Crash Early) | `Books/Canon/03-The-Pragmatic-Programmer.md` |
| `EJ-59` | Effective Java, Item 59 Know and use the libraries | `Books/Language-Specific/22-Effective-Java.md` |
| `SWEG-21` | Software Engineering at Google, Ch 21 Dependency Management (diamond dependencies, semver limits) | `Books/Engineering-Culture-Process/18-Software-Engineering-at-Google.md` |
| `SCS-DH` | Software Supply Chain Security, Dependency hygiene (provenance, new maintainers, pin and review lockfile diffs) | `Standards/08-Supply-Chain-Security.md` |
| `APOSD-17` | A Philosophy of Software Design, Ch 17 Consistency | `Books/Canon/06-A-Philosophy-of-Software-Design.md` |
| `REF-3` | Refactoring, Ch 3 Bad Smells (Alternative Classes with Different Interfaces, Duplicated Code, Shotgun Surgery) | `Books/Canon/05-Refactoring.md` |
| `EIP-ch` | Enterprise Integration Patterns, channels, routing and endpoints (Invalid Message and Dead Letter Channel, Resequencer, Competing Consumers) | `Books/Domain-Systems-Design/38-Enterprise-Integration-Patterns.md` |
| `DDIA-9` | Designing Data-Intensive Applications, Ch 9 Consistency and Consensus | `Books/Domain-Systems-Design/12-Designing-Data-Intensive-Applications.md` |
| `DDIA-11` | Designing Data-Intensive Applications, Ch 11 Stream Processing | `Books/Domain-Systems-Design/12-Designing-Data-Intensive-Applications.md` |
| `RI-stab` | Release It!, stability patterns (Bulkheads) | `Books/Domain-Systems-Design/13-Release-It.md` |
| `GEP-CL` | Google Eng Practices, The CL Author's Guide (small CLs, descriptions) | `Articles/Google-Engineering/03-The-CL-Authors-Guide.md` |
| `GEP-LF` | Google Eng Practices, What to Look For in a Code Review (Complexity, Documentation) | `Articles/Google-Engineering/02-What-to-Look-For-in-a-Code-Review.md` |
| `APOSD-12/13` | A Philosophy of Software Design, Ch 12-13 (comments) | `Books/Canon/06-A-Philosophy-of-Software-Design.md` |
| `JCIP-2` | Java Concurrency in Practice, Ch 2 Thread Safety (check-then-act, by analogy) | `Books/Concurrency/29-Java-Concurrency-in-Practice.md` |
| `XUTP` | xUnit Test Patterns, smell catalog and Ch 8 Transient Fresh Fixtures | `Books/Testing/17-xUnit-Test-Patterns.md` |
| `MF-ND` | Fowler, Eradicating Non-Determinism in Tests | `Articles/Martin-Fowler/16-Eradicating-Non-Determinism-in-Tests.md` |
| `SQLPE-5` | SQL Performance Explained, Ch 5 Clustering Data (covering indexes) | `Books/Performance-Reliability/30-SQL-Performance-Explained.md` |
| `SQLPE-7` | SQL Performance Explained, Ch 7 Partial Results (paging) | `Books/Performance-Reliability/30-SQL-Performance-Explained.md` |
| `OE-cost` | Observability Engineering, cost of telemetry (full-fidelity capture is not free; sample or aggregate deliberately) | `Books/Performance-Reliability/42-Observability-Engineering.md` |
| `SKEET-UTC` | Jon Skeet, Storing UTC is not a silver bullet | `Articles/Jon-Skeet/01-Storing-UTC-Is-Not-a-Silver-Bullet.md` |
| `BB-MCR` | Bacchelli and Bird, Expectations, Outcomes, and Challenges of Modern Code Review (ICSE 2013) | `Papers/05-Expectations-Outcomes-and-Challenges-of-Modern-Code-Review.md` |
| `BB-ET3` | Bach and Bolton, Exploratory Testing 3.0 | `Articles/Bach-Bolton/01-Exploratory-Testing-3.0.md` |
| `SCRUM-DoD` | Scrum Guide, Commitment: Definition of Done | `Standards/10-Scrum-Guide-Definition-of-Done.md` |
| `ANT-HARNESS` | Anthropic, Harness design for long-running application development | `Articles/Anthropic/01-Harness-Design-for-Long-Running-Apps.md` |
| `ANT-BEA` | Anthropic, Building effective agents | `Articles/Anthropic/02-Building-Effective-Agents.md` |
| `RDB-proc` | Refactoring Databases, transition window (both schemas, then contract) | `Books/Canon/47-Refactoring-Databases.md` |
| `AGANS-9` | Debugging, Agans's nine rules | `Books/Performance-Reliability/48-Debugging.md` |
| `DOET-err` | Design of Everyday Things, revised edition (signifiers, gulfs, slips vs mistakes) | `Books/Usability/49-The-Design-of-Everyday-Things.md` |
| `SS-75` | Saltzer and Schroeder, eight protection principles | `Papers/06-The-Protection-of-Information-in-Computer-Systems.md` |
| `TRUST-84` | Thompson, Reflections on Trusting Trust | `Papers/07-Reflections-on-Trusting-Trust.md` |
| `COOK-CSF` | Cook, How Complex Systems Fail | `Papers/08-How-Complex-Systems-Fail.md` |
| `QC-2000` | QuickCheck, Claessen and Hughes, ICFP 2000 (Gill's `smaller` in §5.4; later shrinking libraries are outside this id) | `Papers/09-QuickCheck.md` |
| `EWD-447` | Dijkstra, On the role of scientific thought (separation of concerns) | `Papers/10-On-the-Role-of-Scientific-Thought.md` |
| `SIMON-62` | Simon, The Architecture of Complexity (near-decomposability) | `Papers/11-The-Architecture-of-Complexity.md` |
| `LAMP-78` | Lamport, Time, Clocks, and the Ordering of Events (happened-before) | `Papers/12-Time-Clocks-and-the-Ordering-of-Events.md` |
| `FLP-85` | Fischer, Lynch, Paterson, asynchronous consensus with one unannounced death | `Papers/13-Impossibility-of-Distributed-Consensus.md` |
| `GL-02` | Gilbert and Lynch, Brewer's conjecture for atomic data | `Papers/14-Brewers-Conjecture.md` |
| `GS-94` | Garlan and Shaw, components, connectors, and style (CMU-CS-94-166). Layer sentence and inheritance-is-not-a-connector are in `mithril-architecture`. The style catalog is not | `Papers/15-An-Introduction-to-Software-Architecture.md` |
| `FT-00` | Fielding and Taylor, REST as connector constraints. The fetched PDF prints no journal venue. A request that stands alone, aimed at a resource, is in `mithril-architecture` and `mithril-distributed`. Cookies, frames, and the rest of the style are not | `Papers/16-Principled-Design-of-the-Modern-Web-Architecture.md` |
| `KR-95` | Kruchten, four views plus scenarios (IEEE Software, November 1995). A layer finding names the development view's four-to-six construction layers. The five pictures are not required | `Papers/17-Architectural-Blueprints-The-4-plus-1-View-Model.md` |
| `SAD-18` | Sadowski et al., modern code review at Google (ICSE-SEIP 2018). The design-settled-outside guard is in `mithril-review`. Median 24, ownership, and readability are not | `Papers/18-Modern-Code-Review-A-Case-Study-at-Google.md` |
| `JS-05` | Spolsky, Making Wrong Code Look Wrong (2005). The kind in the name when the type will not separate it, in `mithril-code-quality`. A prefix scheme is not required | `Articles/Joel-Spolsky/05-Making-Wrong-Code-Look-Wrong.md` |
| `PRIV-floor` | Privacy floor: purpose, minimization, retention | `Standards/11-Privacy-Floor.md` |
| `MEM-safe` | Memory safety: bounds, lifetimes, memory-safe languages | `Standards/12-Memory-Safety.md` |
| `SCS-LIC` | Supply-chain note, SPDX license identity (not a CVE) | `Standards/08-Supply-Chain-Security.md` |
