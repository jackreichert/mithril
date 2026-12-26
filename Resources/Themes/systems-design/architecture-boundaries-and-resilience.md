# Architecture: Dependencies, Boundaries & Resilience

> **Systems design.** The same war as [complexity and deep modules](../code-quality/complexity-and-deep-modules.md), fought between components instead of inside them: which way dependencies point, where boundaries sit, and whether the system stays up when its neighbors don't. **Skill:** [`skills/architecture.md`](../../../skills/architecture.md) · agent `mithril-architecture`.

## The idea in one paragraph

A local change breaks a distant component when dependencies point outward, or when one hung call occupies every thread. Garlan and Shaw name the organization as components plus connectors, and a style as vocabulary plus constraints. Kruchten says one diagram cannot hold a running program, a chunk of source, and a machine at once. The mix-up is one word, "layer," used for a dependency arrow, a protocol between neighbors, and a construction stack. SOLID and the Dependency Rule are the remedy at class and component scale: source dependencies point inward, toward policy. Fielding and Taylor constrain the connector instead, and the fetched PDF prints no journal venue. Nygard's stability patterns, in notes that follow 2007, keep one integration point from becoming a cascade. Skip the boundary, and the repair happens during the outage.

## The arc (how the ideas build)

- **A style is a vocabulary, and one picture is not the architecture** (Garlan & Shaw 1994; Kruchten 1995; Fielding & Taylor 2000). An architecture is components plus connectors, a style is vocabulary plus constraints including topology, and inheritance is not a connector. One drawing collapses a running program, a chunk of source, and a machine, so Kruchten uses logical, process, development, and physical views plus scenarios, with about four to six layers only in the development view. Fielding and Taylor say the pure styles omit data, REST requires a request that stands alone aimed at a resource, and the fetched PDF prints no journal venue. The skill names which layer a finding means, and it does not enforce a style catalog or require the five pictures.
- **SOLID as dependency grammar** (Martin, *Agile Software Development* chs. 8-12; *The Principles of OOD*; Clean Architecture ch. 7-11). SRP is one actor, OCP adds code instead of editing the old path, LSP keeps the subtype's promise, and ISP spares a client from methods it does not use. DIP is the load-bearing rule: high-level and low-level code both depend on abstractions the policy owns. That dependence is what makes the inward arrow possible at every scale. Each abstraction has to answer a change you have already seen.
- **Dependencies point inward** (Clean Architecture ch. 22; Cockburn, Hexagonal). The circles run entities, use cases, interface adapters, then frameworks and drivers, and source dependencies point inward. An inner circle knows nothing of an outer one. Hexagonal architecture draws the same rule: the application defines the port, and an adapter implements it. Business rules compile and test with no web server and no database.
- **Boundaries scream the domain** (Clean Architecture ch. 21). The top of the tree should name the use cases, such as accounting, orders, or payroll. A tree of controllers, models, and views names the framework instead, and that layout points the dependency the wrong way. Use cases should be executable without the web, the database, or the UI.
- **Component cohesion and coupling** (Clean Architecture ch. 13-14). REP, CCP, and CRP disagree about grouping: release together, change together, and do not force unused parts on a client. You do not maximize all three. ADP forbids a cycle, SDP says depend toward stability, and SAP says the stable core should be abstract. The balance shifts as the project ages.
- **The package principles came from evolutionary case work** (Martin, *Agile Software Development* chs. 18-22). The payroll system grows first, and the observed pressures then motivate REP, CCP, CRP, ADP, SDP, and SAP. A package boundary is a hypothesis about what changes, releases, and gets reused together. It should move when the evidence moves.
- **Layering discipline** (Fowler, PEAA ch. 1). The three layers are presentation, domain, and data source. Domain logic that leaks into a screen or into SQL is the common finding. This "layer" is a dependency direction. It is not a Garlan and Shaw protocol layer, and it is not Kruchten's four-to-six construction layers.
- **Interfaces harden into contracts** (Hyrum's Law, *Software Engineering at Google* ch. 1). With enough callers, every observable behavior is a dependency, including timing, error strings, and iteration order. Keep the surface small. A change to behavior someone can observe is a breaking change.
- **Production is part of the architecture** (Nygard, *Release It!* ch. 4-5). The notes follow the 2007 edition, and an integration point can hang, refuse, or return slowly. Antipatterns spread that crack through chain reactions, cascading failures, blocked threads, unbounded result sets, and slow responses. Timeout, circuit breaker, bulkhead, fail fast, steady state, and handshaking contain it. Handshaking is protocol back pressure, and a circuit breaker is not a retry.

## Key concepts & frameworks

- **SOLID.** SRP means one actor, not "a function does one thing." DIP is the keystone.
- **The Dependency Rule.** Source-code dependencies point only inward. Frameworks are plugins.
- **Ports and adapters.** The application defines the port. The adapter implements it. Swap adapters, not business rules.
- **Screaming architecture.** Top-level structure names the domain, not the toolkit.
- **REP / CCP / CRP + ADP / SDP / SAP.** Group components on purpose. No cycles. Depend toward stability. You do not maximize the three cohesion rules at once.
- **Hyrum's Law.** Every observable behavior will be depended on. Small interfaces age better.
- **Stability patterns and antipatterns** (Release It!, notes follow 2007). Timeout, circuit breaker, bulkhead, fail fast, steady state, and handshaking (back pressure), against integration points, cascades, and unbounded results.
- **Architectural style** (Garlan & Shaw). Vocabulary of components and connectors, plus constraints. The skill does not enforce the catalog. Inheritance is not a connector.
- **4+1 views** (Kruchten). Logical, process, development, physical, and scenarios. The skill does not require the five pictures. It uses the development-view count, about four to six, so that sentence is not used for a protocol or a network.
- **REST as connector constraints** (Fielding & Taylor). On an HTTP or resource API the skill requires a request that stands alone and a resource as the target. Cookies, frames, and the rest of the constraint set stay unencoded. The fetched PDF prints no journal venue.

## Tensions worth keeping

- **One dependency diagram, four views.** The Dependency Rule is about source-code direction. It lives most naturally in Kruchten's development view and logical view. It does not say which thread a component runs on, or which machine it is mapped to. Review the arrows the skill can see. Do not treat that drawing as the process view or the physical view.
- **Three different "layers."** PEAA and Clean Architecture use layers as a dependency direction: presentation, domain, and data, or the inward circles. Garlan and Shaw use layers as protocol constraints between neighbors. Kruchten's four-to-six layers organize construction in the development view. A finding has to say which sentence it is using.
- **Hide the component, constrain the connector.** SOLID and ports put the policy behind an interface the component owns. REST, for an Internet-scale hypermedia system, puts the constraint on the connector. Each request stands alone, and the target is a resource. A local module boundary and a Web request are different obligations.

## The sources

- ★ [**Clean Architecture** — Martin](../../Books/Clean-Architecture-Trilogy/08-Clean-Architecture.md). SOLID at scale, component principles, the Dependency Rule, screaming architecture.
- [**Agile Software Development** — Martin](../../Books/Engineering-Culture-Process/44-Agile-Software-Development.md). Part II's worked SOLID reasoning, ch. 20's package principles, and the Payroll case study, where abstractions answer an observed change.
- [**The Principles of OOD** — Martin](../../Articles/Robert-Martin/01-The-Principles-of-OOD.md). The original SOLID articles.
- [**Hexagonal Architecture** — Cockburn](../../Articles/Martin-Fowler/12-Hexagonal-Architecture.md). Ports and adapters, the sibling drawing.
- [**Patterns of Enterprise Application Architecture** — Fowler](../../Books/Domain-Systems-Design/11-Patterns-of-Enterprise-Application-Architecture.md). Ch. 1 layering.
- [**Release It!** — Nygard](../../Books/Domain-Systems-Design/13-Release-It.md). Ch. 4-5. The notes follow 2007: stability antipatterns and patterns, including handshaking as back pressure.
- [**Software Engineering at Google** — Winters et al.](../../Books/Engineering-Culture-Process/18-Software-Engineering-at-Google.md). Ch. 1, Hyrum's Law. The note stops at chapter 25.
- [**On the Criteria…** — Parnas](../../Papers/01-On-the-Criteria-to-Be-Used-in-Decomposing-Systems-into-Modules.md). The 1972 root of every boundary argument here.
- [**An Introduction to Software Architecture** — Garlan & Shaw](../../Papers/15-An-Introduction-to-Software-Architecture.md). Components, connectors, and style. The skill names which layer and refuses inheritance as a connector. The style catalog stays unencoded.
- [**The 4+1 View Model** — Kruchten](../../Papers/17-Architectural-Blueprints-The-4-plus-1-View-Model.md). Four views plus scenarios. The skill uses the development-view layer count so that sentence stays distinct. The five pictures are not required.
- [**Principled Design of the Modern Web Architecture** — Fielding & Taylor](../../Papers/16-Principled-Design-of-the-Modern-Web-Architecture.md). REST constrains connectors, and data is an element. The skill requires a request that stands alone, aimed at a resource. The rest of the style stays unencoded.

## What the skill encodes (operational checklist)

- [ ] Trace the arrows: any source-code dependency from business rules outward (to framework, DB, transport) is a finding.
- [ ] A finding that says "layer" names which sentence: source-dependency direction, a protocol between neighbors, or development-view construction layers (about four to six).
- [ ] A source dependency and a runtime connector are separate claims. Inheritance is not a connector.
- [ ] On an HTTP or resource API, each request stands alone and the target is a resource, not an implementation identifier.
- [ ] Business logic in controllers/adapters/SQL → name the layering violation and the move inward.
- [ ] New abstractions belong to the consumer/policy side (DIP), not to the implementation they wrap.
- [ ] Flag dependency cycles between components (ADP) and depend-on-less-stable edges (SDP).
- [ ] Every integration point (remote call, queue, DB) has a timeout; repeated-failure paths have a circuit breaker; shared resources are bulkheaded.
- [ ] Unbounded queries/result sets and missing backpressure on ingest paths are stability findings, not perf nits.
- [ ] Interface additions reviewed against Hyrum's Law: is this observable behavior something we're willing to support forever?

## Connects to

[Complexity & Deep Modules](../code-quality/complexity-and-deep-modules.md) (deep modules are this theme at module scale) · [DDD & Conway's Law](domain-and-conway.md) (what the boundaries should *mean*) · [Distributed Systems](distributed-systems.md) (the stability patterns' home turf) · [Persistence](persistence.md) (the data-source layer's own pattern catalog).
