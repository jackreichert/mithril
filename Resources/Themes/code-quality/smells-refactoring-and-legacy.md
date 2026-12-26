# Smells, Refactoring & Legacy Rescue

> **Code quality.** How code gets better without getting broken: the smell vocabulary, the catalog of behavior-preserving moves, the legacy-code playbook for when there are no tests, and the strategies for replacements too big to do in one step. **Skill:** [`skills/refactor.md`](../../../skills/refactor.md) · agent `mithril-refactor`.

## The idea in one paragraph

The word refactoring gets used for a rewrite that only hopes the behavior survived. In the 1999 book it means a change to internal structure that keeps observable behavior, taken in small steps, with tests green between them. The local note is a flat smell list and Java-era names such as Extract Method, and it is not the 2018 catalog. The five families are written up in the Code Smells article. The online catalog and the skill use later names such as Extract Function, cite chapter 3, and do not list a 2018 chapter map. Feathers covers the loop with no tests: find a seam, pin what the code does now, then restructure. A from-scratch replacement throws away years of bug fixes, so the large moves stay incremental.

## The arc (how the ideas build)

- **Smells give the problem a name** (Refactoring ch. 3; Fowler, *Code Smells*). "This code is bad" does not say what will resist the next change. The 1999 chapter 3 note is a flat list, including Long Method, Feature Envy, Shotgun Surgery, Divergent Change, Data Clumps, and Primitive Obsession. The five families (Bloaters, Object-Orientation Abusers, Change Preventers, Dispensables, Couplers) are the Code Smells article's sorting, and the local book note does not use those headings. Name the smell, then check whether the suggested move fits.
- **Moves give the response mechanics** (Refactoring ch. 6 to 12; the online catalog). A smell without mechanics becomes an improvisation. The 1999 chapters give each move a name, a motivation, and steps that stay green between them, under names such as Extract Method, Move Method, and Parameterize Method. The online catalog and the skill use Extract Function, Move Function, and Parameterize Function for the same ideas. Feature Envy moves toward the data, a conditional on type becomes Replace Conditional with Polymorphism, and a long parameter list becomes Preserve Whole Object or a parameter object.
- **The two-hats rule** (Refactoring ch. 2). A change that adds a feature and restructures the code cannot be reviewed or bisected cleanly. The 1999 chapter says you are either adding function or restructuring, and the book's word for that is the hat. This guide's checklist reads the rule as separate commits. Mixed work is a Code Review problem.
- **A shared schema uses the same word** (*Refactoring Databases*). A schema that other programs still read cannot be renamed in one deploy. A database refactoring keeps behavior across a transition window in which both shapes exist and stay in sync. A change that alters results is a transformation, which is a different hat.
- **Legacy: break the loop at a seam** (Feathers, WELC). You cannot safely restructure code you cannot test, and the test often waits on a dependency. Feathers calls legacy code any code without tests, even when it is recent and tidy. A seam changes behavior without an edit at that place: an object seam, a preprocessing seam, or a link seam. Characterization tests pin what the code does now, bugs included, and Sprout or Wrap puts the new behavior in a tested method while the old body stays uncovered.
- **Dependency-breaking, by the smallest cut** (WELC ch. 25). The catalog is easy to treat as a ranked cookbook. Chapter 25 names twenty-four techniques, including Extract Interface, Parameterize Constructor, Subclass and Override Method, and Break Out Method Object. The note calls the technique the smallest cut that lets a test run, not the design you must keep. The checklist still reaches for the least invasive cut first.
- **Too big for either: replace in flight** (Fowler bliki; Spolsky). A from-scratch rewrite throws away years of accumulated bug fixes for a system that starts at zero. Branch by Abstraction puts a temporary abstraction in front of the component, builds the new implementation beside the old one, and stays on the main line. That is Delivery's complement to a long-lived branch. Strangler Fig is the system-level version: a facade in front, new behavior behind it, and traffic moved over incrementally.
- **Debt decides when** (Fowler, *Technical Debt*). Effort spent on a mess nobody changes does not pay the interest. The quadrant crosses reckless or prudent with deliberate or inadvertent. Prudent deliberate debt, with a repayment plan, is a tool, and reckless debt is damage. Spend the refactoring where the interest is highest, in code you change often.

## Key concepts & frameworks

- **Behavior-preserving, small steps, green between steps.** The definition. Anything else is rewriting.
- **The five smell families** (Bloaters, Object-Orientation Abusers, Change Preventers, Dispensables, Couplers). Sorting by the kind of resistance. This sorting is the Code Smells article. The 1999 book note's chapter 3 is a flat list.
- **Smell to move mapping.** A finding names both halves: the smell, and the catalog move that answers it. Use the 1999 name when citing the local note, and the later name when citing the online catalog or the skill.
- **Legacy code means code without tests** (Feathers). The operational definition that makes the playbook necessary. Recent, tidy, untested code still counts.
- **Seams and enabling points.** Object, preprocessing, and link seams. Behavior can change without editing at the seam. The enabling point is somewhere else.
- **Characterization tests.** Pin actual behavior first, bugs included. They document. They do not judge.
- **Sprout and Wrap.** Add new, tested code alongside untestable old code.
- **Branch by Abstraction vs. Strangler Fig.** In-process replacement versus system-level replacement. Both refuse a big-bang rewrite.
- **The debt quadrant.** Reckless or prudent, crossed with deliberate or inadvertent. Pay the interest-heavy debt first.

## The sources

- ★ [**Refactoring** — Fowler](../../Books/Canon/05-Refactoring.md). The local PDF is the 1999 Java edition: a flat smell list in chapter 3, the moves in chapters 6 to 12, and the two hats. It is not the 2018 catalog. The [online catalog](../../Articles/Martin-Fowler/01-Refactoring-Catalog.md) uses the later move names. [Code Smells](../../Articles/Martin-Fowler/02-Code-Smells.md) is where the five families are written. The skill uses those later names and still cites chapter 3. The catalog note and the skill do not list a 2018 chapter-number map.
- ★ [**Working Effectively with Legacy Code** — Feathers](../../Books/Canon/07-Working-Effectively-with-Legacy-Code.md). Seams, characterization tests, sprout and wrap, and the chapter 25 catalog of twenty-four dependency-breaking techniques.
- [**Refactoring Databases** — Ambler & Sadalage](../../Books/Canon/47-Refactoring-Databases.md). Behavior-preserving schema change, the transition window a shared database requires, and transformations kept out of the word "refactoring."
- [**Technical Debt** — Fowler](../../Articles/Martin-Fowler/03-Technical-Debt.md). The quadrant, and when to pay.
- [**Branch by Abstraction** — Fowler/Hammant](../../Articles/Martin-Fowler/10-BranchByAbstraction.md) and [**Strangler Fig** — Fowler](../../Articles/Martin-Fowler/08-Strangler-Fig-Pattern.md). Large-scale replacement without stopping the world.
- [**Things You Should Never Do, Part I** — Spolsky](../../Articles/Joel-Spolsky/02-Things-You-Should-Never-Do-Part-I.md). Why the rewrite keeps losing.
- [**Clean Code** — Martin](../../Books/Canon/01-Clean-Code.md). Chapter 17 smells and heuristics, cross-checked against Fowler's catalog.

## What the skill encodes (operational checklist)

- [ ] Every refactor finding names the smell *and* the specific catalog move (with mechanics), not just "clean this up."
- [ ] Refactoring commits contain zero behavior change; behavior commits contain zero restructuring (two hats).
- [ ] No refactoring recommendation without a test-safety answer: existing suite, or characterization tests first.
- [ ] Untested code paths get the Feathers playbook: name the seam, least-invasive dependency-breaking technique first.
- [ ] Large-scale restructuring proposals must be incremental (Branch by Abstraction / Strangler Fig). A big-bang rewrite recommendation is itself a finding.
- [ ] Prioritize by debt interest: smells in frequently-changed code outrank identical smells in stable code.

## Connects to

[Readable Code](readable-code.md) (the qualities refactoring restores) · [Test-First](../other/verification/test-first.md) (red-green-*refactor*: the third step is this theme) · [Test Quality](../other/verification/test-quality.md) (resistance-to-refactoring determines whether the net holds) · [Delivery](../systems-design/delivery.md) (Branch by Abstraction is what makes trunk-based development survive big changes).
