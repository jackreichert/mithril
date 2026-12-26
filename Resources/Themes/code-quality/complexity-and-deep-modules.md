# Complexity & Deep Modules

> **Code quality.** The axiom the whole framework derives from: complexity is the only real enemy, and information hiding is the primary weapon. Every later theme is a complexity-management strategy in disguise. **Skills:** [`skills/code-quality.md`](../../../skills/code-quality.md) · [`skills/architecture.md`](../../../skills/architecture.md).

## The idea in one paragraph

A change is expensive when one decision is repeated in many places, or when a reader cannot tell which facts the change depends on. Brooks, following Aristotle, calls the hardness in the conceptual construct essence, and the hardness that attends production accident. Essence here means specifying, designing, and testing that construct. The mix-up is to borrow Moseley and Marks's narrower word, the users' problem, as if Brooks had said it, or to treat the accidental residue as already gone. Unless accident is more than nine-tenths of the effort, shrinking every accidental activity to zero time still fails to yield a tenfold gain. The countermeasure since 1972 is information hiding. Ousterhout restates it in his own vocabulary as a deep module: a small interface in front of a lot of behavior. A shallow module, or a leak treated as a seal, charges every caller for the abstraction and again for what still shows through.

## The arc (how the ideas build)

- **Name the two kinds** (Brooks, *No Silver Bullet*). A cleanup campaign stalls when "hard" means two different things. Essence belongs to the conceptual construct. Accident belongs to how we currently produce the software. The nine-tenths hinge is conditional, and Brooks does not treat the accidental residue as already used up.
- **Locate the culprits** (Moseley & Marks, *Out of the Tar Pit*). A cleanup that removes the users' problem has removed essence. They narrow essence to that problem and name mutable state and explicit control as the multipliers. Avoid what is avoidable, and separate the required accidental residue. In their functional account, extra state means every invoking component carries the new information, monads mark a stateful sublanguage again, and feeders that turn input into relational assignments stay their own component.
- **Make it diagnosable** (Ousterhout, APOSD ch. 2 to 3, public-guide paraphrase). A review needs a named symptom. Those paraphrased chapters name change amplification, cognitive load, and unknown unknowns, caused by dependencies and obscurity. Each increment feels too small to refuse, which is how a tactical tornado leaves a trail other people untangle. The note's strategic spend is about 10 to 20 percent of development time.
- **The 1972 weapon** (Parnas). A split by processing steps shares every decision that will change. Parnas hides each decision likely to change inside one module, drops the assumption that a module is one or more subroutines, and treats hierarchy as a separate good. Temporal decomposition, named in the chapter 5 paraphrase, leaks that decision along the order of execution. EWD 447 and Simon 1962 sit beside this criterion and do not replace it.
- **The next level is the organization of the whole** (Garlan & Shaw, 1994). Once the system is many parts, one hidden decision is no longer the whole design. An architecture is components plus connectors, and a style is vocabulary plus constraints, including topology. Inheritance organizes types and is not a connector, so a deep module and a style answer different questions. The Architecture guide carries the views and the resource-API clause, and the skill names the layer without enforcing a style catalog.
- **The modern form** (Ousterhout, APOSD ch. 4, and later paraphrases). Callers pay the interface, not the line count. The chapter 4 paraphrase calls a module deep when a lot of behavior sits behind a small interface, as with a garbage collector, and shallow when the caller must assemble Java's file stream, buffered stream, and object stream. Later paraphrases say to pull complexity downward, to treat a pass-through layer as a failed change of abstraction, and to define an error out of existence before writing the handler. Those chapters are not pages of the local extract.
- **The caveat that keeps you honest** (Spolsky, *The Law of Leaky Abstractions*). Hiding reduces how often a reader looks inside, and the layer below still has to be understood. Spolsky's law is that a non-trivial abstraction leaks, to some degree. In the note, a bad network shows through TCP, partial failure shows through an RPC, and N+1 queries show through an ORM. The abstraction saves working time, not learning time, so you pay for the layer and for the leak.

## Key concepts & frameworks

- **Essence vs. accident** (Brooks). The triage question before any cleanup: is this hardness in the conceptual construct, or in how we currently produce it? Moseley and Marks ask the narrower question: is it in the users' problem?
- **Separation of concerns** (Dijkstra, EWD 447). Study one aspect while the others are still known to exist. Correctness and desirability are the pair he says gets collapsed.
- **Near-decomposability** (Simon 1962). Short-run approximate independence, and long-run dependence only in aggregate. The criterion is interaction strength, not a hidden decision.
- **State and control as root causes** (Moseley & Marks). Prefer immutability and declarative structure where practical. Every mutable variable is a dimension in the reader's state space.
- **Symptoms: change amplification, cognitive load, unknown unknowns** (APOSD ch. 2, paraphrase). Point at them in review. "This feels complex" becomes "changing X requires touching four files."
- **Causes: dependencies and obscurity** (APOSD ch. 2, paraphrase). Every fix reduces one or the other. A change that does neither is churn.
- **Complexity is incremental** (APOSD ch. 2 to 3, paraphrase). Each increment feels too small to refuse. The suggested design spend is about 10 to 20 percent of development time. A tactical tornado ships a great deal and leaves the untangling to other people.
- **Information hiding** (Parnas 1972). Each module hides one design decision. The interface exposes what, not how.
- **Deep vs. shallow modules; interface is cost, implementation is value** (APOSD ch. 4, paraphrase). Judge by functionality divided by interface cost, not by line count. That ratio is the load-bearing metric in the code-quality and architecture skills.
- **Information leakage and temporal decomposition** (APOSD ch. 5, paraphrase). The same knowledge in two modules means every change ripples across both.
- **Pull complexity downward / define errors out of existence** (APOSD ch. 8 and 10, paraphrase). Put unavoidable pain in the fewest places. Design the error case away before writing the handler.
- **The Law of Leaky Abstractions** (Spolsky). Abstractions save time working, not time learning. Keep the layer count honest.

## The sources

- ★ [**A Philosophy of Software Design** — Ousterhout](../../Books/Canon/06-A-Philosophy-of-Software-Design.md). The operational vocabulary. The local PDF is a 20-page extract: chapter 6, the close of chapter 9, one section of chapter 12, and chapter 21, titled Decide What Matters. Chapters 1 to 5, and the other chapters this guide cites, are paraphrased in the note from public guides. Cite the extract for the pages it contains. Cite the guides, not the PDF, for the rest.
- [**No Silver Bullet** — Brooks](../../Papers/04-No-Silver-Bullet.md). Essence and accident, and the conditional tenfold claim. Companion context: [The Mythical Man-Month](../../Books/Engineering-Culture-Process/20-The-Mythical-Man-Month.md), the 1975 book, chapters 1 to 15. No Silver Bullet is a separate paper. It is not a chapter of that file.
- [**Out of the Tar Pit** — Moseley & Marks](../../Papers/03-Out-of-the-Tar-Pit.md). State and control as the accidental culprits. Required accidental complexity is separated, not deleted.
- [**On the Criteria to Be Used in Decomposing Systems into Modules** — Parnas](../../Papers/01-On-the-Criteria-to-Be-Used-in-Decomposing-Systems-into-Modules.md). Information hiding. The same 1972 paper contains the subroutine sentence and the hierarchy sentence.
- [**On the role of scientific thought** — Dijkstra, EWD 447](../../Papers/10-On-the-Role-of-Scientific-Thought.md). Separation of concerns. Listed. Skill integration follows.
- [**The Architecture of Complexity** — Simon](../../Papers/11-The-Architecture-of-Complexity.md). Near-decomposability. Listed. Skill integration follows.
- [**The Law of Leaky Abstractions** — Spolsky](../../Articles/Joel-Spolsky/04-The-Law-of-Leaky-Abstractions.md). The honesty clause, including "to some degree."
- [**An Introduction to Software Architecture** — Garlan & Shaw](../../Papers/15-An-Introduction-to-Software-Architecture.md). The level above the module. The architecture skill names which layer and refuses inheritance as a connector. The style catalog stays unencoded.

## What the skills encode (operational checklist)

- [ ] Point at symptoms, not vibes: name the change amplification, cognitive load, or unknown-unknown a structure creates.
- [ ] Rate modules by depth: interface cost vs. implementation value. Do not rate them by line count.
- [ ] Flag information leakage: the same design decision encoded in two places; temporal decomposition; pass-through methods and variables.
- [ ] Prefer pulling complexity downward over pushing configuration/decisions up to every caller.
- [ ] Ask "can this error be defined out of existence?" before reviewing how it's handled.
- [ ] Treat added mutable state and added control-flow dependency as costs needing justification.
- [ ] Reject "it's just one small hack" on principle. Complexity is incremental, so the marginal-cost argument is always locally true and globally fatal.

## Connects to

[The Professional's Discipline](../other/practice/professionals-discipline.md) (strategic-vs-tactical is a professionalism decision) · [Readable Code](readable-code.md) (obscurity is one of the two causes; readability attacks it) · [Architecture](../systems-design/architecture-boundaries-and-resilience.md) (dependency management is the other cause, at scale) · [Design Patterns, with Restraint](design-patterns.md) (over-patterning is self-inflicted accidental complexity).
