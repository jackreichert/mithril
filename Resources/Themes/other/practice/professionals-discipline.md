# The Professional's Discipline

> **Other · Practice.** Before construction technique: how a professional plans, commits, estimates, and validates — the checks that happen *around* the code. **Skill:** none at review time (the process agent was retired: a diff carries little evidence of planning). Failure-edge coverage lives in [`skills/test-quality.md`](../../../../skills/test-quality.md).

## The idea in one paragraph

The worst failures look technical and are not: an unlisted edge, an unmapped dependency, an estimate that was a wish, or a yes that should have been a no. The named discipline is a pair of moments around the code. Before you write, check the problem, sketch more than one design, and send a thin slice through the whole stack. A commitment is "I will, by a date," and "should" or "soon" is not one. After you write, check the written requirements, the cost of the hot path, and the assumptions the code added. The mix-up is the man-month: people and months do not trade, and adding people to a late project makes it later because communication grows with the pairs. The cost is a date nobody believed, which slips one day at a time.

## The arc (how the ideas build)

- **Say no precisely, say yes precisely** (Martin, *The Clean Coder* ch. 2–3). Raise a specific objection when you see that the promise cannot be kept. A late surprise costs more than the argument would have. A commitment names the work and the date. "I'll try" and "should be done soon" sound cooperative and bind nobody.
- **Prerequisites before construction** (McConnell, *Code Complete* ch. 3). Measure twice, cut once: know the problem, whether the requirements are sane, and what the architecture has already decided, before the code starts. A defect that arrives in construction costs far more than the same change made on paper. Match the ceremony to the risk. This is not a demand for a finished waterfall spec on every job.
- **Design it twice** (Ousterhout, APOSD ch. 11). For a decision that will be expensive to change, sketch at least one genuinely different alternative and compare them. The contrast shows assumptions a single sketch keeps invisible. Two names for the same idea do not count. The deliverable is a rejected shape you can explain.
- **Tracer bullets and blast radius** (Hunt & Thomas, *The Pragmatic Programmer*). A tracer bullet is a thin end-to-end slice in the real environment, which you keep and thicken. It is not a prototype you meant to throw away. Before the change, map what else it can force to change. Design by Contract writes the preconditions, postconditions, and invariants down so those assumptions can be checked.
- **Estimate with evidence, not hope** (Spolsky, *Painless Software Schedules*; Martin, *Clean Coder* ch. 10). Break the work into small tasks, and keep the original estimate beside the current estimate and the actual hours. An estimate is a probability, not a promise and not a single number you can be ordered to shrink. Move the schedule when that record moves. Do not move it because the deadline needs a different answer.
- **Replan from measured delivery** (Martin, *Agile Software Development* ch. 3). A user story makes scope negotiable. Velocity is how much finished work fit in the last iteration. It is not a target you talk upward. Keep the iteration length fixed, and change which stories you accept when the measured throughput, the estimates, or the priorities change.
- **Respect the physics** (Brooks, *The Mythical Man-Month*, the 1975 book, chapters 1–15). Brooks's Law says that adding people to a late project adds training and communication before it adds output. The Tower of Babel had materials, people, time, and a goal, and it still failed because the work could not stay coordinated. No Silver Bullet, the anniversary essays, and the recantation are not chapters of that file.
- **Validate after, on purpose** (McConnell ch. 25–26; Martin ch. 7). An acceptance test says whether the written story happened. A click-through and a good feeling do not. Code tuning starts from a measurement of the hot path, not from a guess about which line is slow. List the assumptions the implementation added, and either check them or flag them.

## Key concepts & frameworks

- **Commitment grammar** (Clean Coder). "I will, by <date>" is a commitment. "I'll try," "should," and "soon" are not. Say the specific objection when you see it.
- **Prerequisites and upstream cost** (Code Complete ch. 3). A hole in the problem, the requirements, or the architecture becomes rework during construction, where the repair costs far more than a change on paper.
- **Design it twice** (APOSD ch. 11). Compare designs that hide different knowledge. Do not commit to the first idea that works.
- **Tracer bullets and the walking skeleton** (Pragmatic Programmer; the walking skeleton is GOOS ch. 4). Build the thin end-to-end path first. Add thickness after that path is real.
- **Blast radius** (Pragmatic Programmer, the decoupling chapters). Name what a change can force to change before you make it.
- **Evidence-based scheduling** (Spolsky). Track estimates against actuals. The schedule is a measurement. The later method turns past ratios into a distribution of ship dates, not one brave day.
- **Brooks's Law and coordination** (*The Mythical Man-Month*, ch. 2 and ch. 7). Adding people late grows the pairs who must communicate. The Tower of Babel is a coordination failure, not a talent failure. This note is the 1975 book, chapters 1–15. It does not contain No Silver Bullet or the essence-and-accident essay.
- **Pre-flight and post-validation.** Before the code: edge cases written down, an alternative considered, dependencies mapped, the design sketched twice, and the estimate stated with a confidence rather than as a wish. After the code: the written requirements are met, the hot path's Big-O is acceptable, the new assumptions are surfaced, and the contracts that name those assumptions are checked. The checklist below is the same discipline, with the tracer bullet called out on its own line.

## The sources

- ★ [**The Clean Coder** — Martin](../../../Books/Clean-Architecture-Trilogy/09-The-Clean-Coder.md). Saying no, the shape of a real yes, acceptance tests, and estimation as a probability.
- [**Code Complete** — McConnell](../../../Books/Canon/02-Code-Complete.md). Ch. 3 prerequisites; ch. 5 design in construction; ch. 8 defensive programming; ch. 25–26 measure before you tune.
- [**The Pragmatic Programmer** — Hunt & Thomas](../../../Books/Canon/03-The-Pragmatic-Programmer.md). Tracer bullets, pragmatic paranoia, Design by Contract, and decoupling.
- [**The Mythical Man-Month** — Brooks](../../../Books/Engineering-Culture-Process/20-The-Mythical-Man-Month.md). Brooks's Law and the Tower of Babel. This file is the 1975 book, chapters 1–15. No Silver Bullet, the anniversary essays, and the recantation are not in it.
- [**A Philosophy of Software Design** — Ousterhout](../../../Books/Canon/06-A-Philosophy-of-Software-Design.md). Ch. 11, design it twice; ch. 3, strategic work versus tactical work.
- [**Painless Software Schedules** — Spolsky](../../../Articles/Joel-Spolsky/03-Painless-Software-Schedules.md). Small tasks, original and current estimates, and a schedule updated from actuals. (Environment check: [The Joel Test](../../../Articles/Joel-Spolsky/01-The-Joel-Test.md).)
- [**Agile Software Development** — Martin](../../../Books/Engineering-Culture-Process/44-Agile-Software-Development.md). Ch. 2, practices that fail when you drop the ones that make them safe; ch. 3, velocity from finished work; ch. 4, acceptance tests as the completion of a story.

## What the skill encodes (operational checklist)

- [ ] Pre-flight: edge cases enumerated in writing before implementation starts.
- [ ] Pre-flight: at least one alternative design named and rejected for a stated reason (design-it-twice evidence).
- [ ] Pre-flight: dependencies and blast radius mapped. What does this change touch, and what touches it?
- [ ] Pre-flight: the first slice is a tracer bullet (end-to-end, thin), not a fully-built bottom layer.
- [ ] Pre-flight: the estimate is a real commitment or explicitly labeled an estimate. Never "should be fine."
- [ ] Post-validation: implementation checked against the *written* requirements, not the remembered ones.
- [ ] Post-validation: Big-O stated for the hot paths under production-shaped data.
- [ ] Post-validation: assumptions the code introduced are listed and either verified or flagged.

## Connects to

[Complexity & Deep Modules](../../code-quality/complexity-and-deep-modules.md) (strategic vs. tactical is this theme's daily decision) · [Specification by Example](../verification/specification-by-example.md) (acceptance criteria as the post-validation oracle) · [Code Review](../verification/code-review.md) (the reviewer audits what pre-flight should have produced) · [Delivery](../../systems-design/delivery.md) (the walking skeleton is the tracer bullet, industrialized).
