# Specification by Example

> **Other · Verification.** The layer upstream of test quality: getting the *right* behavior specified before any code exists, as concrete examples that are simultaneously the requirement, the acceptance test, and documentation that cannot go stale. **Skill:** acceptance-scenario quality is checked by [`skills/test-quality.md`](../../../../skills/test-quality.md) · agent `mithril-test-quality`; the review contract lives in the `/mithril` router and [`skills/review.md`](../../../../skills/review.md).

## The idea in one paragraph

Most requirement failures are ambiguity at specification time, not a misunderstanding discovered in review. A sentence such as "handle invalid input gracefully" fits several behaviors, and the disagreement shows up late. Adzic's named move is the key example: one concrete case that is the requirement, the acceptance test, and the living documentation. This library's note does not give a count of about fifty case studies. It treats the named cases as illustrations of constraints, not as templates to copy. The mix-up is a scenario file written by a developer after the code, or a script of clicks that hides the rule. The examples are worked out by business, development, and testing together, cut down to the cases that change the outcome, and automated through a thin glue layer. The cost of skipping that work is a suite that locks in the wrong rule, or a document that drifts because the build never runs it.

## The arc (how the ideas build)

- **Derive scope from goals** (Adzic, chapter 5): Do not accept a feature list as the goal. Start from why the change exists and work back to the smallest scope that achieves it. People who understand the why can propose a cheaper what. Illustrating the wrong scope faithfully is still the wrong scope.
- **Specify collaboratively** (chapter 6): Business, development, and testing meet in one workshop, the trio later called the three amigos, because a spec written alone encodes one person's assumptions. The cross-examination is the requirements work. A scenario file a developer writes alone after the fact is automation, not specification.
- **Illustrate with examples, then refine to key examples** (chapters 7 and 8): Replace an abstract "shall" with a concrete case, then keep only the examples that change the outcome, including the boundary and not the incidental detail. One example is about one concept. Exhaustive combinations belong to unit tests or property tests, not to the spec.
- **Declarative, in the ubiquitous language** (Adzic; Evans): Write "given an overdrawn account," not "when I click login and type." A scenario scripted against the current screen is brittle, the Fragile Test from the test quality guide, and it buries the rule. The words are the ubiquitous language from the domain-driven design and Conway's law guide, negotiated in the specs.
- **Automate without changing the spec** (chapter 9): The glue layer is thin, separate, and technical. The spec text stays readable to the people who agreed to it. An assertion about an implementation detail inside a feature file has changed the specification into a script.
- **Validate frequently, and let the documentation live** (chapters 10 and 11; Humble and Farley chapter 8; *The Clean Coder* chapter 7): Run the specs in the acceptance stage on every change, because a spec that does not run rots into fiction. When they run, they are the documentation, since a disagreement fails the build. *The Clean Coder* chapter 7 treats an acceptance test written with the business as how "done" is executed, and it calls the usual failure a communication failure rather than a missing document.
- **Test the specs themselves** (acceptance-level mutation): Change the system's behavior, or the examples' expected outcomes, and confirm that the suite objects. Specs that pass against a wrong system are decoration. This is the acceptance-level analogue of the mutation check in the test quality guide, not a claim that GOOS chapter 19 is a mutation chapter.

## Key concepts & frameworks

- **Key example.** One concrete case with three jobs: requirement, acceptance test, and documentation. It is one case. It is not a QuickCheck property over generated inputs, and it is not a Hoare triple or a Meyer precondition and postcondition. Those two live in the [QuickCheck note](../../../Papers/09-QuickCheck.md) so the distinction has a file to point at. Combinatorial exhaustion still belongs to unit tests and property tests.
- **Three amigos, or a specification workshop.** The collaboration that surfaces edge cases before code exists. Presence is not the same as a summary written afterward.
- **Declarative versus imperative scenarios.** Business intent versus user-interface mechanics. This is the most common spec finding.
- **Given-When-Then.** The grammar this theme uses for one behavior per scenario. Parameterize only values that change the outcome. The Adzic note mentions Gherkin as a file the business does not read when a tool is rolled out without the workshop. It does not teach a separate grammar chapter.
- **Thin automation layer.** Glue code binds the spec to the system. The spec text stays clean.
- **Living documentation.** Validated continuously and organized so a person can find the rule. It is the antidote to the stale wiki.
- **Executable specification as a gate.** The acceptance stage in the delivery guide runs the business's own words against the build.

## The sources

- [**Agile Software Development** (Martin)](../../../Books/Engineering-Culture-Process/44-Agile-Software-Development.md). Chapter 3: stories as planning units the team revises when the data change. Chapter 4: acceptance tests as the executable definition of story completion, distinct from programmer tests. Chapter 18: the payroll iteration begins from stories and use cases, not from a database and a GUI. The implementation narrative is chapter 19, not chapter 18.
- ★ [**Specification by Example** (Adzic)](../../../Books/Testing/28-Specification-by-Example.md). The process patterns and the case-study evidence. The note is from public chapter guides, not a local book. It does not state a count of about fifty studies.
- [**The Clean Coder** (Martin)](../../../Books/Clean-Architecture-Trilogy/09-The-Clean-Coder.md). Chapter 7: acceptance tests, written with the business and automated, as how "done" is executed. Ambiguity is a communication failure.
- [**Continuous Delivery** (Humble & Farley)](../../../Books/Engineering-Culture-Process/19-Continuous-Delivery.md). Chapter 8: the automated acceptance-test stage, through a public interface, after the commit stage. A recorded user-interface script is not that stage.
- [**Domain-Driven Design** (Evans)](../../../Books/Domain-Systems-Design/10-Domain-Driven-Design.md). The ubiquitous language the examples are written in.

## What the skill encodes (operational checklist)

- [ ] Every scenario has a definite, testable outcome. "Handles gracefully" and friends are findings.
- [ ] Imperative/UI-coupled steps → rewrite declaratively at the behavior level.
- [ ] One rule per scenario; scenarios asserting several rules are split.
- [ ] Parameters audited: only outcome-changing values parameterized; scene-setting constants moved to Background/setup.
- [ ] Vocabulary check against the domain language. Spec terms that contradict the code's domain terms are a domain-driven design and Conway's law finding surfacing here.
- [ ] Boundary examples present (the edge the rule turns on), combinatorial exhaustion absent.
- [ ] Specs wired into the build (executed, not decorative); unexecuted feature files flagged as rotting documentation.
- [ ] Glue layer thinness: implementation assertions in feature files → layering finding.

## Connects to

[Test-First](test-first.md) (the failing acceptance test that starts the outside-in loop) · [Test Quality](test-quality.md) (the layer below; same brittleness physics) · [DDD & Conway's Law](../../systems-design/domain-and-conway.md) (the ubiquitous language, negotiated in examples) · [Delivery](../../systems-design/delivery.md) (the acceptance stage that keeps the documentation alive) · [The Professional's Discipline](../practice/professionals-discipline.md) (post-validation against written acceptance criteria).
