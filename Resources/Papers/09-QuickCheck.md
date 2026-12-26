---
title: "QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs"
authors: Koen Claessen, John Hughes
year: 2000
category: Paper
focus: Properties as Haskell functions, random generators, conditional properties, the limit of what the 2000 paper specifies
---

# QuickCheck — Claessen & Hughes (ICFP 2000)

Fifth ACM SIGPLAN International Conference on Functional Programming, pp. 268–279. DOI 10.1145/351240.351266. The paper introduces QuickCheck as a small Haskell library: you write a property as a function, and the tool tries to falsify it with randomly generated inputs. That is the whole idea, and it is easy to over-read. Later QuickCheck, and the ports people actually run, added machinery this paper does not specify. The citation `QC-2000` means this paper. It does not mean whatever the current library does. Listed for the test-quality theme. Skill integration follows.

## What the 2000 paper specifies

**Properties are Haskell functions.** A property is ordinary code that returns true or false for an input, universally quantified over that input. The test is "try to find an input where this returns false," not "write an example and an expected constant."

**Generators.** The `Arbitrary` class supplies a generator for a type. Generators are values in a `Gen` type, so the tester can compose them, bias them, and size them. Custom generators are part of the paper, because the distribution of inputs is part of the test.

**Conditional properties.** The operator `==>` restricts a property to inputs that satisfy a precondition. Inputs that fail the precondition are discarded, not counted as passes. A precondition that almost never holds will silently test nothing useful. That pitfall is why the paper also gives you a way to see the distribution.

**Seeing the distribution.** `classify` and `collect` report what kind of inputs were actually tried. A property that passed on a thousand trivial cases has not tested the branch you care about. The paper treats that observation as part of using the tool, not as a coverage metric. There is no coverage number.

**The counterexample is the generated value that failed.** When a test fails, the tool shows the input it tried. That input is whatever the generator produced. It is not a value the tool has minimized.

## What this citation does not include

The word "shrink" does not occur. Section 2 prints the generated arguments that failed. Section 5.4 records a case study: Andy Gill extended `Arbitrary` with `smaller`, a list of smaller similar values, and adapted the tester so that, once a counterexample is found, it tries to find a smaller one. That extension is in the paper. It is the paper's report of Gill's work. It is not the shrinking later QuickCheck, Hypothesis, fast-check, jqwik, and proptest ship, and `QC-2000` is not a citation for those libraries.

Stateful and model-based testing in the later commercial Erlang tool sits outside this citation as well.

## Three instruments, kept apart

An example, a property, and a proof obligation answer different questions.

1. **Example.** Beck's column "Simple Smalltalk Testing: With Patterns" starts from a fixture, because the state space is too large to try by hand. `should:` checks one prediction about that fixture. The column does not state the red-green-refactor loop.
2. **Property.** Section 2 of this paper tries a function on generated arguments and prints those arguments when the property returns false. The claim is that many values were tried. One named case is not that claim.
3. **Proof obligation.** Hoare writes `P {Q} R`. Read with the reservation he states, it says that if the program terminates successfully, the properties of its results are described by `R`. The same paper contrasts that obligation with trying particular cases. Meyer's opening move is a contract of preconditions and postconditions, and the contract does not by itself guarantee reliability.

Dijkstra's remark in EWD 340 sits beside the three: testing can be a very effective way to show the presence of bugs, and it is hopelessly inadequate for showing their absence. A green run is not a proof of absence. This library has no separate note for EWD 340, Hoare, or Meyer. Those sentences live here so a theme can point at them without a dangling link. Fowler's "Is Design Dead?" uses tests as the safety that makes the rest of XP's design practice affordable. That claim is about design cost. It does not answer the absence question.

## Why Mithril cites it

A unit test that names one example cannot state "for all inputs of this shape, this holds." QuickCheck is the source for that move: the property is the oracle, and the cases are generated. Test-quality review can ask for a property when the behavior is a law (round-trip, idempotence, a parser and a printer, a monotonic quantity) and the examples would be an incomplete sample.

The 2000 limits belong in the same review. A property with a precondition that discards almost every input is a green run that did not test. A failing case quoted from a modern tool may be a value that tool reduced. Say which tool. Attribute Gill's `smaller` list to section 5.4, and attribute Hypothesis, fast-check, jqwik, and proptest to those tools.

## Pairs with

- Theme [Test quality](../Themes/other/verification/test-quality.md) — properties as a kind of oracle beside example tests.
- [xUnit Test Patterns](../Books/Testing/17-xUnit-Test-Patterns.md) and [Khorikov](../Books/Testing/27-Unit-Testing-Principles-Practices-Patterns.md) — example tests, smells, and the four pillars. QuickCheck does not replace them for a behavior that is one scenario.
- The Pragmatic Programmer's later property-based testing chapter points at this lineage. The chapter is not this paper, and it describes shrinking that the 2000 paper does not specify.
