# Test Quality: The Suite as an Asset

> **Other · Verification.** What separates a suite that enables change from one that punishes it: the four pillars, the double taxonomy, the smell catalog, flakiness eradication, and distribution strategy — with coverage demoted to what it really is. **Skill:** [`skills/test-quality.md`](../../../../skills/test-quality.md) · agent `mithril-test-quality` (mutation floor: [`skills/gates.md`](../../../../skills/gates.md)).

## The idea in one paragraph

A test suite is a codebase you have agreed to maintain, and the only question is whether it pays rent. Khorikov's named model multiplies four scores, protection against regressions, resistance to refactoring, fast feedback, and maintainability, so a zero wipes the test out. The mix-up is coupling the test to implementation, which methods ran and in what order, instead of to behavior the caller can see. Teams lose resistance to refactoring first, and then the suite fails on renames that did not change behavior. Coverage is the other mix-up, because a high percentage can come from a test with no assertion, so the number is only a negative signal. The cost is a suite that punishes a harmless change, or a green coverage number that does not notice when behavior changes. The check for that second failure is a mutation score at the gates, and the GOOS note's chapter 19 is not that oracle.

## The arc (how the ideas build)

- **The baseline is arrange, act, assert, plus F.I.R.S.T.** (Osherove's second edition; Clean Code chapter 9): Osherove's note is the 2014 second edition, C# and NUnit, not a third edition. Chapter 2 names arrange, act, and assert, and the note does not use the F.I.R.S.T. acronym. Clean Code chapter 9 names fast, independent, repeatable, self-validating, and timely. One act per test, and the name states the behavior and the expected outcome.
- **The valuation model multiplies four pillars** (Khorikov chapter 4): Score protection against regressions, resistance to refactoring, fast feedback, and maintainability, and raise the worst score because the value is the product. The first two trade off: refuse failures that do not mark broken behavior, without giving up real protection. He will not trade resistance away, because a suite that cries wolf stops being a suite.
- **Test behavior, not implementation** (Khorikov; *GOOS* chapter 24): Assert outcomes a caller can observe, not private methods or call sequences. An interaction assertion bets that the conversation is the requirement, and usually it is not. Chapter 24 calls the resulting brittleness overspecification.
- **Doubles, precisely** (Fowler, *Mocks Aren't Stubs*; Osherove chapters 3 and 4; xUnit Test Patterns chapter 11): A dummy, a fake, a stub, a spy, and a mock are different tools. A stub feeds an answer and is not judged, and a mock verifies an outgoing call. *GOOS* says to mock roles you own, at boundaries, and not third-party concrete types or your own internals. Over-mocking is the London failure, and it zeroes resistance to refactoring.
- **The smell catalog** (Meszaros, chapters 15 and 16): An obscure test does not say what it proves, an eager test stuffs several behaviors into one method, a mystery guest hides the fixture, and hard-coded data hides how input and output relate. A fragile test fails on a change it did not mean to pin, an erratic test does not give the same answer twice, and a slow test trains the team not to run the suite. A shared fixture is a chapter 18 strategy that risks interaction, not a smell name in those two chapters. Naming the symptom points at a repair.
- **Flakiness is eradicated, not managed** (Fowler, *Eradicating Non-Determinism in Tests*): The causes are shared state, a sleep instead of a callback or a poll, a direct clock read, a remote service, and a resource leak. Quarantine can protect the pipeline while you fix the cause, and the article puts a hard limit on it so the quarantine does not become a graveyard. A permanent quarantine is a deleted test with extra steps. The skill's finding is the root cause, not a retry annotation.
- **Shape follows context** (Cohn's pyramid; Vocke; Dodds's trophy; Fowler's shapes essay): Lower tests are faster and more precise, and the ice-cream cone, mostly manual and end to end, is the anti-pattern. Fowler's pyramid note calls a high-level test a second line of defense, so reproduce the bug with a unit test before the fix. The trophy's thick middle fits when units are trivial glue, and the honeycomb-versus-pyramid fight is often the word "unit," solitary versus sociable, rather than cost per signal.
- **The honest numbers** (Khorikov chapter 1; *Software Engineering at Google* chapter 11): Coverage is a negative signal and a corrupting target, which is what the gates and metrics guide enforces. Mutation asks whether a test fails when behavior changes. Beck's chapter 17 says statement coverage is only a start and records a Jester run, and the GOOS note does not put that oracle in chapter 19. The Beyoncé Rule says that if you liked a behavior, you should have put a test on it, so unprotected behavior is fair game for breakage.
- **A property is an oracle for a law** (QuickCheck, ICFP 2000): Write "for all inputs of this shape, this holds" as a function and try to falsify it, and section 2 prints the generated arguments that failed. Section 5.4 records Gill's `smaller` list, the word "shrink" does not occur, and later shrinking libraries are outside `QC-2000`. An example, this property, and a proof obligation, Hoare's triple with the termination reservation and Meyer's contract, stay three instruments in the QuickCheck note. A precondition that discards almost every input is a pass that did not test.

## Tensions worth keeping

- **Protection ⇄ resistance.** More assertions catch more regressions and break on more refactors. Resolve toward observable behavior. Assert what the caller can see, and nothing the caller cannot see.
- **Solitary ⇄ sociable units.** Both are legitimate (Fowler, *UnitTest*). What is not negotiable is that the choice is deliberate and that the double count stays small.

## The sources

- ★ [**Unit Testing: Principles, Practices, and Patterns** (Khorikov)](../../../Books/Testing/27-Unit-Testing-Principles-Practices-Patterns.md). The four pillars, in chapter 4, and the behavior-versus-implementation rule. Chapter 1 is the coverage trap.
- [**The Art of Unit Testing** (Osherove)](../../../Books/Testing/16-The-Art-of-Unit-Testing.md). The 2014 second edition, C# and NUnit. Chapter 2 names arrange, act, and assert. Chapter 8's pillars are trustworthy, maintainable, and readable. The note does not use the F.I.R.S.T. acronym, and it is not a third edition.
- [**xUnit Test Patterns** (Meszaros)](../../../Books/Testing/17-xUnit-Test-Patterns.md). The smell catalog and the fixture strategies. Appendices are not chapters.
- [**GOOS** (Freeman & Pryce)](../../../Books/Testing/15-Growing-Object-Oriented-Software-Guided-by-Tests.md). Chapter 20: listen to the tests. Chapter 24: flexibility, which is where overspecification shows up. Chapter 19 in this note is failure handling in the auction example, not a mutation oracle.
- [**Mocks Aren't Stubs**](../../../Articles/Martin-Fowler/13-Mocks-Arent-Stubs.md) · [**UnitTest**](../../../Articles/Martin-Fowler/14-UnitTest.md) · [**Test Pyramid**](../../../Articles/Martin-Fowler/15-Test-Pyramid.md) · [**Eradicating Non-Determinism**](../../../Articles/Martin-Fowler/16-Eradicating-Non-Determinism-in-Tests.md) · [**Shapes of Testing**](../../../Articles/Martin-Fowler/17-Diverse-Fantastical-Shapes-of-Testing.md). Fowler's testing articles.
- [**Software Engineering at Google**](../../../Books/Engineering-Culture-Process/18-Software-Engineering-at-Google.md). Chapter 11: the Beyoncé Rule, and testing culture at scale. Coverage measures that a line ran, not that a result was checked.
- [**Clean Code** (Martin)](../../../Books/Canon/01-Clean-Code.md). Chapter 9: tests held to production standards, and the F.I.R.S.T. properties.
- [**Test-Driven Development: By Example** (Beck)](../../../Books/Testing/14-Test-Driven-Development-By-Example.md). Chapter 17: statement coverage is only a start, and a Jester run. Not a mutation-score manual.
- [**QuickCheck** (Claessen & Hughes, ICFP 2000)](../../../Papers/09-QuickCheck.md). Properties as Haskell functions, generators, conditional properties, and Gill's `smaller` in section 5.4. Cite `QC-2000` for that paper. Cite later libraries for their shrinking. The same note holds the example and the proof obligation so this theme can point at them.

## What the skill encodes (operational checklist)

- [ ] Score suspect tests against the four pillars; a zero on any pillar is the finding (name which).
- [ ] Assertions on private state, call order, or internal collaborators → behavior-coupling finding with the observable-outcome rewrite.
- [ ] Test names state behavior + expected outcome; `test1`/`testGetUser` style → finding.
- [ ] One act per test; multi-behavior tests split (Eager Test).
- [ ] Doubles audited: right kind (stub for queries, mock for commands), owned roles only, minimal count.
- [ ] Flaky patterns (sleeps, real clock, real network, shared mutable fixtures) → root-cause finding, not a retry annotation.
- [ ] Coverage cited only as a negative signal; missing-mutation-signal on critical logic → route to gates.
- [ ] New/changed behavior without a covering test → Beyoncé Rule finding.

## Connects to

[Test-First](test-first.md) (the loop that produces these tests) · [Specification by Example](specification-by-example.md) (the acceptance layer above) · [Gates & Metrics](gates-and-metrics.md) (coverage floors and mutation scores, measured) · [Readable Code](../../code-quality/readable-code.md) (tests are code; Obscure Test is its readability failure).
