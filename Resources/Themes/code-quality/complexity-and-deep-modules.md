# Complexity & Deep Modules

> **Code quality.** The axiom the whole framework derives from: complexity is the only real enemy, and information hiding is the primary weapon. Every later theme is a complexity-management strategy in disguise. **Skills:** [`skills/code-quality.md`](../../../skills/code-quality.md) · [`skills/architecture.md`](../../../skills/architecture.md).

## The idea in one paragraph

Software has exactly one structural enemy: complexity — anything that makes a system hard to understand or safely change. Brooks divides the difficulties, following Aristotle, into essence and accident. Essence belongs to the nature of the software: specifying, designing, and testing the conceptual construct. Accident attends production and is not inherent. The abstract's accidental examples are severe hardware constraints, awkward programming languages, and lack of machine time. The tenfold claim is a conditional hinge: unless accident is more than nine-tenths of the effort, shrinking every accidental activity to zero time still fails to yield an order-of-magnitude gain. He does not treat the accidental residue as already gone. Moseley & Marks narrow essence to the users' problem, locate the culprits in mutable **state** and explicit **control**, and add required accidental complexity, which is separated rather than deleted. Ousterhout gave working engineers the operational vocabulary: complexity shows up as **change amplification**, **cognitive load**, and **unknown unknowns**, it is caused by **dependencies** and **obscurity**, and it accumulates *incrementally*, one small "just this once" at a time. The counterweapon has been on the record since 1972: Parnas's **information hiding** — decompose systems around design decisions likely to change, not around execution steps — which Ousterhout modernizes, in his own vocabulary, as the **deep module**: a simple interface hiding a rich implementation, where the interface is the *cost* a module charges every reader and the implementation is the *value* it delivers. Spolsky adds the honest caveat: all non-trivial abstractions, to some degree, are leaky, so hiding is a discount, never an exemption. Two nearby cuts stay distinct. Dijkstra's separation of concerns (EWD 447) is studying one aspect while knowing the others exist. Simon's near-decomposability is short-run approximate independence and long-run aggregate dependence. Neither is Parnas's criterion.

## The arc (how the ideas build)

- **Name the two kinds** (Brooks, *No Silver Bullet*) — essence belongs to the conceptual construct; accident belongs to how we currently produce it. The nine-tenths hinge is conditional. The campaign is against accident, and it is not a claim that accident has already been used up.
- **Locate the culprits** (Moseley & Marks, *Out of the Tar Pit*) — mutable state multiplies the state space a reader must reason about; explicit control ordering adds dependencies the problem never asked for. Avoid what is avoidable. Separate required accidental complexity. Feeders, which turn input into relational assignments, are their own component. The functional tradeoff they record is that adding state means adjusting every invoking component to carry the extra information; monads reintroduce a marked stateful sublanguage.
- **Make it diagnosable** (Ousterhout, APOSD ch. 2–3) — three symptoms you can point at in review: change amplification (one conceptual change touches many places), cognitive load (how much a reader must hold in their head), unknown unknowns (the worst: you can't tell *what* you must know). Two causes: dependencies and obscurity. And the killer property: complexity is incremental — it arrives in changes that are each individually defensible, which is why "zero tolerance" is the only workable posture and why tactical programming compounds into a "tactical tornado."
- **The 1972 weapon** (Parnas) — modularize around *design decisions that are likely to change*, hiding each inside one module, rather than decomposing by the steps of the processing flow. The same paper drops the assumption that a module is one subroutine, and it treats hierarchy and a clean decomposition as independent. Temporal decomposition — modules that mirror execution order — is the canonical leakage smell. EWD 447 and Simon 1962 are the two distinctions that sit beside this weapon and do not replace it.
- **The next level is the organization of the whole** (Garlan & Shaw, 1994) — once the system is many parts, algorithms, data structures, and even a single hidden decision are no longer the whole design problem. An architecture is components plus connectors. A style adds the constraints on how they combine. Inheritance organizes types and is not a connector. A deep module and a style answer different questions. The architecture skill names which layer it means and does not treat inheritance as a connector. It does not enforce a style catalog. Theme 05 carries the views and the resource-API clause.
- **The modern form** (Ousterhout, APOSD ch. 4–10) — a module's **interface is cost, implementation is value**; depth is the ratio. Deep modules (file I/O behind five calls) amortize their interface; shallow modules charge more interface than they deliver. Corollaries: pull complexity *downward* (better one implementer suffers than every caller), make modules somewhat general-purpose (deeper), different layer = different abstraction (pass-through methods are a smell), and **define errors out of existence** — the best error handling is an API where the error case can't arise.
- **The caveat that keeps you honest** (Spolsky, *The Law of Leaky Abstractions*) — all non-trivial abstractions leak; the network shows through the RPC, the disk shows through the ORM. Hiding reduces how often readers must look inside, not whether they ever will — so each layer must earn its keep, because you pay for the abstraction *and* for the leak.

## Key concepts & frameworks

- **Essence vs. accident** (Brooks) — the triage question before any cleanup: is this hardness in the conceptual construct, or in how we currently produce it? Moseley and Marks ask the narrower question: is it in the users' problem?
- **Separation of concerns** (Dijkstra, EWD 447) — one aspect, studied while the others are still known to exist. Correctness and desirability are the pair he says gets collapsed.
- **Near-decomposability** (Simon 1962) — short-run approximate independence, long-run aggregate dependence. Interaction strength, not a hidden decision.
- **State and control as root causes** (Moseley & Marks) — prefer immutability and declarative structure where practical; every mutable variable is a dimension in the reader's state space.
- **Symptoms: change amplification · cognitive load · unknown unknowns** (APOSD ch. 2) — reviewable, pointable evidence; "this feels complex" becomes "changing X requires touching four files."
- **Causes: dependencies + obscurity** (APOSD ch. 2) — every fix reduces one or the other; if a change does neither, it's churn.
- **Complexity is incremental** (APOSD ch. 2–3) — the case for strategic (invest ~10–20% in design) over tactical programming; no single commit ever *feels* like the one that ruined the codebase.
- **Information hiding** (Parnas 1972) — each module hides one design decision; interfaces expose *what*, never *how*.
- **Deep vs. shallow modules; interface = cost, implementation = value** (APOSD ch. 4) — the single most load-bearing metric in the `code-quality` and `architecture` skills.
- **Information leakage & temporal decomposition** (APOSD ch. 5) — the same knowledge encoded in two modules ripples every change across both.
- **Pull complexity downward / define errors out of existence** (APOSD ch. 8, 10) — locate unavoidable pain in the fewest places; design the error case away before writing the handler.
- **The Law of Leaky Abstractions** (Spolsky) — abstractions save time working, not time learning; keep the layer count honest.

## The sources

- ★ [**A Philosophy of Software Design** — Ousterhout](../../Books/Canon/06-A-Philosophy-of-Software-Design.md) — the operational core; read chs. 1–5 before anything else in this library.
- [**No Silver Bullet** — Brooks](../../Papers/04-No-Silver-Bullet.md) — essential vs. accidental; the campaign framing. (Companion context: [The Mythical Man-Month](../../Books/Engineering-Culture-Process/20-The-Mythical-Man-Month.md).)
- [**Out of the Tar Pit** — Moseley & Marks](../../Papers/03-Out-of-the-Tar-Pit.md) — state and control as the accidental culprits; the FP/relational thought experiment.
- [**On the Criteria to Be Used in Decomposing Systems into Modules** — Parnas](../../Papers/01-On-the-Criteria-to-Be-Used-in-Decomposing-Systems-into-Modules.md) — information hiding. The same 1972 paper contains the subroutine sentence and the hierarchy sentence.
- [**On the role of scientific thought** — Dijkstra, EWD 447](../../Papers/10-On-the-Role-of-Scientific-Thought.md) — separation of concerns. Listed. Skill integration follows.
- [**The Architecture of Complexity** — Simon](../../Papers/11-The-Architecture-of-Complexity.md) — near-decomposability. Listed. Skill integration follows.
- [**The Law of Leaky Abstractions** — Spolsky](../../Articles/Joel-Spolsky/04-The-Law-of-Leaky-Abstractions.md) — the honesty clause, including "to some degree."
- [**An Introduction to Software Architecture** — Garlan & Shaw](../../Papers/15-An-Introduction-to-Software-Architecture.md) — the level above the module. The architecture skill names which layer and refuses inheritance as a connector. The style catalog stays unencoded.

## What the skills encode (operational checklist)

- [ ] Point at symptoms, not vibes: name the change amplification, cognitive load, or unknown-unknown a structure creates.
- [ ] Rate modules by depth: interface cost vs. implementation value — not by line count.
- [ ] Flag information leakage: the same design decision encoded in two places; temporal decomposition; pass-through methods and variables.
- [ ] Prefer pulling complexity downward over pushing configuration/decisions up to every caller.
- [ ] Ask "can this error be defined out of existence?" before reviewing how it's handled.
- [ ] Treat added mutable state and added control-flow dependency as costs needing justification.
- [ ] Reject "it's just one small hack" on principle — complexity is incremental, so the marginal-cost argument is always locally true and globally fatal.

## Connects to

[The Professional's Discipline](../other/practice/professionals-discipline.md) (strategic-vs-tactical is a professionalism decision) · [Readable Code](readable-code.md) (obscurity is one of the two causes; readability attacks it) · [Architecture](../systems-design/architecture-boundaries-and-resilience.md) (dependency management is the other cause, at scale) · [Design Patterns, with Restraint](design-patterns.md) (over-patterning is self-inflicted accidental complexity).
