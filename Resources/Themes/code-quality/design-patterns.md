# Design Patterns, with Restraint

> **Code quality.** The GoF catalog as shared vocabulary and smell-triggered toolset, plus the modern refinements and the explicit counterweight against using patterns as a substitute for thought. **Skill:** pattern misuse is checked by [`skills/code-quality.md`](../../../skills/code-quality.md) · agent `mithril-code-quality` (the standalone patterns agent was retired).

## The idea in one paragraph

A conditional on type, or a new subclass for every combination, is a force that needs a name. The Gang of Four catalog gives the name and a pre-debugged shape for a recurring pair: what varies, and what must stay ignorant of it. Two habits stated before the 23 patterns carry more of the book than any single entry: program to an interface, and favor composition over inheritance. The mix-up is to install a pattern because the catalog looks sophisticated, or to hear "factory" and build a class hierarchy when a static factory is one method. The cost is extra interfaces that hide no behavior, which is a shallow module in the Complexity guide, plus a global instance that tests all share. The useful habit is recognition. A smell points at the pattern, and a pattern whose force is gone is a class to remove.

## The arc (how the ideas build)

- **The two meta-principles first** (GoF, introduction). Callers that name a concrete class cannot swap the implementation, and inheritance fixes the choice at compile time. Program to an interface, so callers depend on the requests an object accepts. Favor composition, which can be swapped at run time, over inheritance, which is white-box reuse fixed when the class is compiled. Much of the catalog is those two habits applied to one tension.
- **The catalog as vocabulary** (GoF; Head First Design Patterns). A class diagram is not yet a shared name. The shorthand is creational (Factory Method, Abstract Factory, Builder, Singleton, Prototype), structural (Adapter, Facade, Decorator, Composite, Proxy, Bridge, Flyweight), and behavioral (Strategy, State, Observer, Command, Template Method, Iterator, Visitor, Chain of Responsibility, Mediator, Memento, Interpreter). The library's Head First notes follow the 2004 first edition, which teaches some of these as full chapters and parks Bridge, Builder, Chain of Responsibility, Flyweight, Interpreter, Mediator, Memento, Prototype, and Visitor in an appendix. The book's contribution is the force behind each pattern.
- **Recognition by smell** (Refactoring; the skill's core table). A pattern installed before a smell appears is a scaffold, so read the smell first. A conditional on type points at Strategy, State, or Replace Conditional with Polymorphism, the 1999 name. Duplicated skeletons point at Template Method, a subclass explosion at Decorator or Bridge, a boundary mismatch at Adapter, and a subsystem with too many doors at Facade. The moves are the path, and the pattern is where they arrive.
- **Compound patterns** (HFDP ch. 12; PEAA web-presentation patterns). An acronym with no forces is cargo cult. Head First chapter 12, in the 2004 edition, unpacks MVC as Strategy for the controller, Composite for a view of views, and Observer so the model can notify views. Fowler's enterprise note rebalances the same presentation problem for the web: a page controller or a front controller, and a template view or a transform view.
- **Modern refinements** (Bloch, *Effective Java*). The classic diagram is sometimes heavier than the language. Item 17 keeps a value immutable, which shrinks the shared state the Complexity guide treats as the culprit. Item 18 prefers composition to a fragile base class, item 1 is one static factory method rather than a Gang of Four factory, and item 2 replaces telescoping constructors with a builder. Enums, lambdas, and try-with-resources already cover a singleton, a strategy or command, and a disposal ceremony, so the heavyweight class form is the smell.
- **The counterweight** (Ousterhout, APOSD ch. 19, public-guide paraphrase). A pattern with no live force adds interface cost and hides nothing. The paraphrase says to use a pattern when the problem is the one it solved, and that forcing a different problem into it produces a familiar worse shape. Getters and setters are the shallow case that paraphrase names. A singleton used as shared data is the Gang of Four access-point consequence and Head First chapter 5, Visitor belongs where that catalog requires double dispatch, and a factory around one constructor is Martin's caution, so those findings stay off the chapter 19 paraphrase.
- **Patterns emerge from pressure** (Martin, *Agile Software Development* chs. 6, 13 to 30). A pattern added before a force appears is speculative generality. The bowling episode and the Payroll, Weather Station, and ETS studies add one only after the code shows deferred execution, substitutable behavior, or a stable structure whose operations change. Those studies warn that Singleton and Monostate are global mutable state, that a transparent proxy hides remote failure, and that Template Method fixes the variation by inheritance. When the force is gone, the weather-station study treats the pattern class as something to delete.

## Tensions worth keeping

- **Vocabulary ⇄ cargo cult.** The same catalog that compresses communication also invites decoration. Resolution: a pattern is justified by a *named force* (what varies, what must not know about it). A finding that recommends a pattern must state the force, and a finding may equally recommend *removing* one.
- **Classic form ⇄ language feature.** Where the language absorbed the pattern (enum singleton, lambda strategy), the classic class-diagram form is the smell, not the solution.

## The sources

- ★ [**Design Patterns** — Gamma, Helm, Johnson, Vlissides](../../Books/Canon/04-Design-Patterns-GoF.md). The catalog, and the two habits that come before it.
- [**Head First Design Patterns** — Freeman & Robson](../../Books/Engineering-Culture-Process/21-Head-First-Design-Patterns.md). The notes follow the 2004 first edition, not the 2020 edition. Forces made memorable. Chapter 12 decomposes MVC. The appendix holds the leftover patterns.
- [**Effective Java** — Bloch](../../Books/Language-Specific/22-Effective-Java.md). Items 1, 2, 3, 9, 17, 18, and 42. The note is items 1 to 90 from public guides. There is no local copy.
- [**A Philosophy of Software Design** — Ousterhout](../../Books/Canon/06-A-Philosophy-of-Software-Design.md). Chapter 19 is a public-guide paraphrase, not a page of the local extract. Use a pattern for the problem it solved. Getters and setters are the shallow case.
- [**Refactoring** — Fowler](../../Books/Canon/05-Refactoring.md). The local note follows the 1999 Java edition. Patterns as refactoring destinations, including Replace Conditional with Polymorphism. That file is not the 2018 catalog.
- [**Agile Software Development** — Martin](../../Books/Engineering-Culture-Process/44-Agile-Software-Development.md). Worked case studies in which patterns emerge from tests, refactoring, and observed variation, with cautions around Singleton, transparent Proxy, and inheritance-heavy Template Method.
- [**Patterns of Enterprise Application Architecture** — Fowler](../../Books/Domain-Systems-Design/11-Patterns-of-Enterprise-Application-Architecture.md). Web presentation: page controller, front controller, template view, and transform view.

## What the skill encodes (operational checklist)

- [ ] Name patterns already latent in the diff (recognition), with the smell that invoked them.
- [ ] Every pattern recommendation states the force: what varies, what must stay ignorant of it. No force, no pattern.
- [ ] Flag pattern abuse as findings: Singleton-as-global-state, Visitor without double-dispatch need, factory chains with one product.
- [ ] Prefer the language-native form where one exists; flag heavyweight classic forms the language has absorbed.
- [ ] Composition-over-inheritance violations (deep hierarchies, fragile base classes, protected-field coupling) → name the compositional alternative.
- [ ] Immutability first for value-like types; mutable "pattern" participants get scrutiny (an Observer mutating shared state is two findings).
- [ ] When simpler-without wins, say so explicitly. "no pattern needed" is a valid, valuable review outcome.
- [ ] When a pattern's original force is absent or has disappeared, recommend removing it; textbook-correct structure without a live justification is over-patterning.

## Connects to

[Complexity & Deep Modules](complexity-and-deep-modules.md) (a needless pattern is a shallow module) · [Readable Code](readable-code.md) (pattern names are the biggest names in the codebase; they must be honest) · [Smells, Refactoring & Legacy Rescue](smells-refactoring-and-legacy.md) (the moves that carry code *to* a pattern) · [Architecture](../systems-design/architecture-boundaries-and-resilience.md) (Adapter/Facade at the boundary scale; DIP is program-to-interface writ large).
