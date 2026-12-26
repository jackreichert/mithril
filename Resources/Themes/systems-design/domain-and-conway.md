# Domain-Driven Design & Conway's Law

> **Systems design.** Where boundaries should *mean* something: model the business in its own language, split the system where the language splits, and expect the org chart to ship itself. **Skill:** [`skills/architecture.md`](../../../skills/architecture.md) (DDD patterns + Conway sections) · agent `mithril-architecture`.

## The idea in one paragraph

The [architecture guide](architecture-boundaries-and-resilience.md) says dependencies point inward. This guide says what they point at: a model of the business in the expert's own words. Evans calls that shared vocabulary the ubiquitous language, used in speech, diagrams, tests, and class names. The mix-up is a translation tax, where the expert says a policy lapses and the code says `deactivateRecord`, or one model forced to serve two languages. Entities, value objects, aggregates, repositories, and domain services structure a single model. Bounded contexts draw the line where the language changes, and distillation spends depth on the core domain. Conway's 1968 observation is that the communication structure ships in the system. Team Topologies, this library's carrier for that paper, runs the law forward and bounds each team by cognitive load.

## The arc (how the ideas build)

- **One language, everywhere** (Evans, Part I). The ubiquitous language is the model, not a glossary beside it. Class names, method names, and tests use the expert's words. When the conversation renames a concept, the code renames it too. Divergence between the two is the earliest modeling failure.
- **Tactical blocks** (Evans, Part II). Entities are identity over time, and value objects are immutable values, so a float for money is a missing value object. An aggregate's root guards the invariants, one transaction touches one aggregate, and a cross-aggregate reference is an identity. A repository looks like a collection. A domain service holds an operation that belongs to no single object.
- **Refactoring toward deeper insight** (Evans, Part III). Models are found in the work, not finished at kickoff. A breakthrough makes an implicit idea explicit, such as a `Money` type or an overbooking policy. That move is the [smells and refactoring guide](../code-quality/smells-refactoring-and-legacy.md), aimed at the domain language.
- **Bounded contexts** (Evans, Part IV). The same word can mean different things in sales and in shipping. One class that tries to mean both corrupts each model. Draw the boundary where the language changes, and keep each context internally consistent. A context map records the relationship at the border.
- **The anti-corruption layer.** A clean context that must talk to a legacy or foreign model translates at the border. The anti-corruption layer stops the foreign shape from seeping in. It is the [architecture guide's](architecture-boundaries-and-resilience.md) adapter, with a modeling job.
- **Distillation** (Evans, Part IV ch. 15). Distillation puts the deep model on the core domain, where the business can win. A generic subdomain is not a source of advantage, so buy it or staff it cheaply. The supporting mass merely has to exist. This guide calls that mass a supporting subdomain.
- **The org chart ships** (Conway 1968, "How Do Committees Invent?"). A system's structure copies the communication structure of the organization that built it. Conway is a force. Team Topologies is this library's carrier for the paper. Fighting that communication structure loses.
- **Run it forward** (Skelton & Pais, *Team Topologies*, 2019). The inverse Conway maneuver shapes the teams so the communication you need is cheap. The four types are stream-aligned (the default), enabling, complicated-subsystem, and platform. The three modes are collaboration, X-as-a-service, and facilitating. Cognitive load is the budget: a team owns what fits in its head, which is also the size of a bounded context or a service.

## Key concepts & frameworks

- **Ubiquitous language.** Code and conversation share one vocabulary. Divergence is a finding.
- **Entity vs. value object.** Identity versus value. Immutable value objects remove a class of state bugs (see [complexity and deep modules](../code-quality/complexity-and-deep-modules.md)).
- **Aggregate = consistency + transaction boundary.** Invariants live at the root. Cross-aggregate consistency is eventual by design.
- **Repository.** A collection-shaped persistence seam. This is the domain-facing half of the [persistence guide](persistence.md).
- **Bounded context and context mapping.** One model per language region. Explicit relationships between regions.
- **Anti-corruption layer.** Translate at the border. Never import a foreign model wholesale.
- **Core / supporting / generic distillation.** The core is where the business wins. Generic subdomains are not a source of advantage. Supporting subdomain is this guide's name for the note's supporting mass.
- **Conway's Law + Inverse Conway Maneuver.** Architecture and the org chart are one design problem. Team cognitive load bounds context size. Conway 1968 is the root. Team Topologies (2019) is this library's carrier.

## The sources

- ★ [**Domain-Driven Design** — Evans](../../Books/Domain-Systems-Design/10-Domain-Driven-Design.md). The whole arc: language, building blocks, contexts, distillation.
- [**Team Topologies** — Skelton & Pais](../../Books/Engineering-Culture-Process/26-Team-Topologies.md). The 2019 book: four team types, three interaction modes, cognitive load, and the inverse Conway maneuver. (Conway's 1968 paper is the root; Team Topologies is this library's carrier for it.)
- [**Patterns of Enterprise Application Architecture** — Fowler](../../Books/Domain-Systems-Design/11-Patterns-of-Enterprise-Application-Architecture.md). Ch. 2 domain-logic patterns: when a full domain model earns its cost, and when a transaction script is the honest low end.
- [**Clean Architecture** — Martin](../../Books/Clean-Architecture-Trilogy/08-Clean-Architecture.md). The Dependency Rule the domain model sits at the center of.

## What the skill encodes (operational checklist)

- [ ] Names in code that contradict the domain expert's vocabulary → ubiquitous-language finding (with the domain word as the fix).
- [ ] Domain concepts hiding in primitives (money as float, status as string) → introduce the value object.
- [ ] Transactions spanning multiple aggregates, or invariants enforced outside the root → aggregate-boundary finding.
- [ ] Foreign/legacy model types imported deep into a context → prescribe an anti-corruption layer at the border.
- [ ] One model straining to serve two languages ("customer" meaning different things) → propose the context split.
- [ ] Deep-modeling effort spent on generic subdomains (hand-rolled auth, bespoke billing) while the core is anemic → distillation finding.
- [ ] Service/module boundaries that no team can own within its cognitive load → Conway finding, stated as a design risk.

## Connects to

[Architecture](architecture-boundaries-and-resilience.md) (the mechanics these boundaries run on) · [Specification by Example](../other/verification/specification-by-example.md) (specs written in the ubiquitous language) · [Distributed Systems](distributed-systems.md) (service boundaries = bounded contexts, or a distributed monolith results) · [Persistence](persistence.md) (repositories and aggregate-shaped transactions at the data layer).
