# Gates & Metrics: Measure, Don't Opine

> **Other · Verification.** The objective floor beneath the reading agents: what a tool can measure, a threshold can enforce, and a human should therefore never argue about — plus the failure mode of every metric that becomes a target. **Skill:** [`skills/gates.md`](../../../../skills/gates.md) · agent `mithril-gates` (enforcement: [`hooks/pre-commit`](../../../../hooks), thresholds: [`CONSTITUTION.md`](../../../../CONSTITUTION.md)).

## The idea in one paragraph

Some questions a tool can decide, and people still argue about them in review. The named split is simple: agents opine, and gates measure. Lint, complexity, length, duplication, a coverage floor, a mutation score, and CRAP each target a different failure, against a threshold that is written down and versioned. The mix-up is to treat a passing number as the definition of good code. Coverage is the sharp case. Khorikov's chapter 1 says chasing the percentage produces tests with no assertions, so coverage is only a floor and a negative signal. Humble and Farley put the same lesson in the pipeline: a quality check that cannot fail the build is decoration. The cost of worshipping the number is a green gate over a suite that cannot fail, or a length cap that slices a clear function into shallow pieces.

## The arc (how the ideas build)

- **The pipeline made quality enforceable** (Humble and Farley, *Continuous Delivery*): The commit stage runs the fast checks and fails the build on a breach. A check that cannot fail anything is advice, and advice loses to deadlines. This framework puts the fastest checks in the pre-commit hook and stages expensive ones, including mutation, later.
- **Static analysis scales what reviewers should not spend attention on** (*Software Engineering at Google*, chapter 20): Tricorder's lesson is that a mechanical finding belongs in the workflow, and that a noisy check gets ignored and then turned off. False positives spend attention the team does not have. Human review stays on what a tool cannot see, which is design, the top of the code review guide's ladder.
- **What to measure, and why each number earns its slot**: Lint settles mechanical consistency, and cyclomatic complexity is a crude branch-path proxy, not Ousterhout's whole account. Length only warns: the readable code guide says length alone is not the defect, and the close of APOSD chapter 9 in the local extract says that past a few dozen lines more splits add interfaces. Duplication is tool-visible but not safely "rule two," because Fowler puts it after revealing intention and Clean Code chapter 12 puts it second. Dependency freshness is the security review guide's supply-chain floor.
- **Coverage, demoted honestly** (Khorikov chapter 1; *Software Engineering at Google* chapter 11): Low coverage shows under-testing, and high coverage shows nothing, because a test with no assertion still runs the lines. Use a floor, never a target. A drop in the diff is a signal, and a rise is not a virtue. Mandating 100 percent is how you buy a suite that cannot fail.
- **Mutation is the oracle** (this gate's measurement, not a GOOS chapter): Change behavior on purpose and count how many of those changes the suite kills, which is the test quality guide's first pillar and the question coverage cannot answer. The GOOS note's chapter 19 is failure handling in the auction example, not this oracle. Beck's chapter 17 says statement coverage is only a start and records a Jester run, which is not a scoring manual. The check is expensive, so it is scheduled rather than run on every commit.
- **CRAP names the compounding risk** (Savoia and Evans): Change Risk Anti-Patterns flags a method that is both complex and undertested, and the formula lives in the citations file rather than in a slogan about "complexity squared." A simple untested function is not the same finding as a complex untested one, and a complex function that is tested is not that finding either. It is the one metric in the set from outside the book canon, kept because it catches the interaction.
- **Thresholds are policy, so they are versioned** (the Constitution): The numbers live in one reviewable place and change by pull request, not by mood. Apply the floor to changed code first, and report repo-wide breaches as debt, which is the boy-scout practice in Clean Code chapter 1 and the smells, refactoring, and legacy rescue guide. A ratchet beats an amnesty. The floor only rises.
- **The failure mode is worship** (Goodhart, applied): *Software Engineering at Google* chapter 7 states the warning without Goodhart's name: once the number is the target, people optimize the number. Coverage targets breed assertion-free tests, length caps breed the shallow helpers the readable code guide warns about, and complexity caps breed splits that move branches without removing them. The gate reports and judgment interprets. The reading agents exist because the floor is not the ceiling.

## Key concepts & frameworks

- **Agents opine, gates measure.** That is the framework's division of labor.
- **Commit-stage discipline** (*Continuous Delivery*). Fast checks gate every change. A check that cannot fail the build is decoration.
- **The metric set.** Lint, cyclomatic complexity, function length, duplication, a coverage floor, a mutation score, and CRAP. Each one is aimed at a different failure.
- **Coverage as a negative indicator.** A floor, not a target, with a warning about the perverse incentive.
- **Mutation score.** The gate's direct measure of whether the suite can fail when behavior changes. Not GOOS chapter 19.
- **CRAP.** Complexity together with undertestedness. The interaction term. The formula is in the citations file.
- **Versioned thresholds and ratchets.** Policy as code, changed code first, and a floor that only rises.
- **Goodhart's law.** Every proxy decays when people optimize it. Gates are floors, not definitions of good.

## The sources

- ★ [**Continuous Delivery** (Humble & Farley)](../../../Books/Engineering-Culture-Process/19-Continuous-Delivery.md). The pipeline as enforcement, and the commit-stage gate.
- [**Software Engineering at Google** (Winters et al.)](../../../Books/Engineering-Culture-Process/18-Software-Engineering-at-Google.md). Chapter 11 on coverage culture. Chapter 20 on static analysis that developers do not ignore. Chapter 7 on metrics that become targets.
- [**GOOS** (Freeman & Pryce)](../../../Books/Testing/15-Growing-Object-Oriented-Software-Guided-by-Tests.md). Chapter 20: a hard-to-write test is a design problem. Chapter 24: brittleness from saying more than the caller needs. Chapter 19 in this note is failure handling in the example, not mutation.
- [**Test-Driven Development: By Example** (Beck)](../../../Books/Testing/14-Test-Driven-Development-By-Example.md). Chapter 17 says statement coverage is only a start and records a Jester run. That is not the gate's scoring manual.
- [**Unit Testing** (Khorikov)](../../../Books/Testing/27-Unit-Testing-Principles-Practices-Patterns.md). Chapter 1: the coverage-as-target trap.
- [**A Philosophy of Software Design** (Ousterhout)](../../../Books/Canon/06-A-Philosophy-of-Software-Design.md) and [**Clean Code** (Martin)](../../../Books/Canon/01-Clean-Code.md). What the complexity and length numbers are proxies for. The local APOSD file is a 20-page extract. The length argument cited here is the close of chapter 9, which that extract does contain. It does not contain chapter 19.
- **CRAP** (Savoia & Evans, 2007). Citation in [`Originals/Citations/Articles.md`](../../../Originals/Citations/Articles.md).

## What the skill encodes (operational checklist)

- [ ] Run the tools; report each metric as measured-value vs. explicit threshold → pass/fail. No adjectives.
- [ ] Thresholds read from the versioned source (Constitution/config), never improvised per run.
- [ ] Changed code held to the floor first; repo-wide breaches reported as debt inventory, not diff blockers.
- [ ] Coverage reported as floor-compliance and delta only; never praised as a positive score.
- [ ] Mutation survivors on critical paths listed by name. Each is an untested behavior wearing a covered line.
- [ ] CRAP-flagged functions get the pairing prescription: reduce complexity or add characterization tests (the smells, refactoring, and legacy rescue guide) before change.
- [ ] Tool absence/failure stated explicitly (same honesty rule as the security review guide). A gate that didn't run is not a gate that passed.
- [ ] Metric-gaming patterns (assertion-free tests, branch-relocating splits) escalated to the reading agents as findings.

## Connects to

[Test Quality](test-quality.md) (the pillars these numbers approximate) · [Code Review](code-review.md) (gates free the human ladder's lower rungs) · [Delivery](../../systems-design/delivery.md) (the pipeline stages where each gate runs) · [Readable Code](../../code-quality/readable-code.md) (the judgment the length and complexity proxies must not replace).
