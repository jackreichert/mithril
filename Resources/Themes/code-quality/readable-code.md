# Readable Code: Naming, Functions, Comments

> **Code quality.** The craft of code a stranger can maintain in six months, and the two most famous disagreements in the canon, resolved by judgment instead of dogma. **Skill:** [`skills/code-quality.md`](../../../skills/code-quality.md) · agent `mithril-code-quality`.

## The idea in one paragraph

Obscurity is one of the two causes of complexity in the Complexity guide, so a stranger's reading time is the cost that matters. The shared method is names that carry information, one narrative per function, comments for what the code cannot say, and errors handled in one place or defined away. The mix-up is a single length rule, or a single ban on comments. Martin wants functions hardly ever twenty lines. The local Ousterhout extract says that past a few dozen lines, further cuts add interfaces. Fowler's note of Beck puts reveals-intention before no-duplication. Clean Code's emergence chapter puts no duplication before expression. Treating those orders as one rule produces either a clever abstraction that hides the intent, or a pile of shallow functions.

## The arc (how the ideas build)

- **The frame: four rules, in priority order** (Beck via Clean Code ch. 12; Fowler, *Beck's Design Rules*). When the goals conflict, promoting the removal of duplication above intent produces an abstraction that is too clever. Fowler's note of Beck is passes the tests, reveals intention, no duplication, fewest elements. Clean Code chapter 12 lists tests, then no duplication, then expression, then the fewest classes and methods. The higher rule in the order you are following wins.
- **Names carry the information budget** (Clean Code ch. 2; APOSD ch. 14, paraphrase; *Art of Readable Code*). A vague name makes every reader re-derive the meaning. Clean Code asks for names that reveal intent, can be said aloud, and can be searched, with one word for one concept. The chapter 14 paraphrase, a public guide and not a page of the local extract, treats a name as a tiny abstraction, and one word for a file block and a disk block hides the wrong write. Boswell and Foucher want specific words and units so the name is unambiguous.
- **A name can plant the fact that makes a line wrong** (Spolsky, 2005). A line is hard to judge when the distinguishing fact sits somewhere else. The essay is an argument with invented code, not a study: Apps Hungarian marks a kind the type will not separate, and Systems Hungarian only restates a storage type. The skill asks for the kind in the name when two values share a type. It does not require a prefix, and a type that already separates them is enough.
- **Functions: one narrative, one level** (Clean Code ch. 3; Code Complete ch. 5 to 7). A long function hides more than one story, and a flag argument is two functions sharing a name. Clean Code wants one thing at one level of abstraction, few arguments, command-query separation, and functions hardly ever twenty lines long. Code Complete says a routine does not exist to meet a length quota. In the studies he reviews, routines up to about two hundred lines were not more error-prone per line, while structural and data complexity did correlate with errors.
- **And the counterpoint that matters** (APOSD, close of ch. 9 in the local extract). Length alone is a weak reason to split. The extract says shorter functions help only until a function is on the order of a few dozen lines. Past that, more cuts add interfaces, and pieces that must be read together are not independent. Extract when the new name abstracts a real subproblem, and keep the narrative together when the split is only a call chain.
- **Comments: failure vs. design, the second great tension** (Clean Code ch. 4; APOSD extract, one section of ch. 12). A comment fails by restating the next line, and it fails by leaving out a fact the code cannot carry. Martin says to rewrite so the comment is unnecessary, then keep intent, a warning, or a contract. The extract defends an interface comment and does not treat a very long method name as a better substitute. The skill deletes narration of what the code already says, and it asks for why, invariants, and contracts.
- **Errors: handle once, or define away** (Clean Code ch. 7; APOSD ch. 10, paraphrase; Pragmatic Programmer fail-fast). Scattered handlers and null checks hide the main story. Clean Code wants an exception with context, and it refuses null returns and null parameters. The chapter 10 paraphrase asks first whether the API can define the error out of existence. The Pragmatic Programmer says continuing after a nil or an impossible case corrupts data farther away, and an assertion is for a case you believe cannot happen, not for input you were supposed to reject.
- **Duplication, formatting, consistency** (Clean Code ch. 5, 17; Code Complete ch. 31; APOSD ch. 17, paraphrase). Two similar snippets are not automatically one copied decision. DRY, in the Pragmatic Programmer, is duplicated knowledge, so lookalikes that encode different decisions may stay apart. Formatting lowers cognitive load, and Code Complete says a shared layout rule matters more than which brace style wins. Leave that enforcement to Gates and Metrics.

## Tensions worth keeping

- **Small functions ⇄ deep modules.** Line count is a heuristic; interface-to-implementation ratio is the measure. Default when in doubt: fewer, deeper functions.
- **Comments as failure ⇄ comments as design.** Never narrate the code; always record why, invariants, and non-obvious contracts. A missing "why" comment is as much a finding as a redundant "what" comment.
- **Hide the decision ⇄ show the kind.** Parnas wants a module's storage format invisible to its callers. Spolsky wants the kind of a value visible at the use. Those are different secrets. Hide the representation. Keep a dangerous confusion visible in the name when the type system will not.

## The sources

- ★ [**Clean Code** — Martin](../../Books/Canon/01-Clean-Code.md). Chapters 2 to 5, 7, 12, and 17: naming, functions, comments, formatting, error handling, and the smell list. Chapter 12 orders the four rules as tests, no duplication, expression, then minimal elements.
- ★ [**A Philosophy of Software Design** — Ousterhout](../../Books/Canon/06-A-Philosophy-of-Software-Design.md). The local PDF is a 20-page extract. The length counterpoint is the close of chapter 9. The comment counterpoint is one section of chapter 12. Chapters 10, 14, 15, 17, and 18 in this guide are public-guide paraphrases. The four excuses, including "code is self-documenting," and the comments-first habit live in those paraphrases.
- [**Code Complete** — McConnell](../../Books/Canon/02-Code-Complete.md). Chapters 5 to 7 on construction, including the routine-length studies. Chapter 31 on layout. Chapter 25: performance claims need measurement.
- [**The Art of Readable Code** — Boswell & Foucher](../../Books/Language-Specific/23-The-Art-of-Readable-Code.md). The test is time to understand. Names, comments, and extracting a subproblem that has its own inputs and outputs.
- [**The Pragmatic Programmer** — Hunt & Thomas](../../Books/Canon/03-The-Pragmatic-Programmer.md). DRY as knowledge, not similar text. Fail fast. Design by Contract.
- [**Beck's Design Rules** — Fowler](../../Articles/Martin-Fowler/05-Becks-Design-Rules.md). Passes the tests, reveals intention, no duplication, fewest elements. Fowler keeps intention before the removal of duplication.
- [**Making Wrong Code Look Wrong** — Spolsky](../../Articles/Joel-Spolsky/05-Making-Wrong-Code-Look-Wrong.md). A special case of a name: the fact that makes a line wrong has to be on the line. The skill asks for the kind in the name when the type will not separate it. A prefix scheme stays unencoded. The exception argument stays unencoded.
- [**FP Basics series** — Martin](../../Articles/Robert-Martin/05-FP-Basics-series.md) + [Clean Architecture ch. 6](../../Books/Clean-Architecture-Trilogy/08-Clean-Architecture.md). Immutability and side-effect isolation as readability tools. The series drops races, deadlocks, and locks when shared state is not mutable. The architecture chapter segregates the state a real system still has.

## What the skill encodes (operational checklist)

- [ ] Every flagged name gets a concrete better name in the finding, not just "unclear."
- [ ] When two values share a type and mixing them is the bug, the finding asks for the kind in the name at the use. A prefix is not required. A type that already separates them is enough.
- [ ] Function findings argue depth (interface cost vs. value), not raw length.
- [ ] Extract only when the new name genuinely abstracts; flag fragmented call-chains as harshly as long functions.
- [ ] Comments narrating *what* → remove; missing *why*/invariant/contract comments → add. Both directions are findings.
- [ ] Error handling: one handling site per error; context in the message; no null returns/params; ask "can this error be defined out of existence?" first.
- [ ] Duplication findings identify the duplicated *knowledge* (the decision that will diverge), not just similar text.
- [ ] Style/formatting nits are deferred to linters and gates. Review attention goes to what tools can't see.

## Connects to

[Complexity & Deep Modules](complexity-and-deep-modules.md) (readability attacks obscurity; depth attacks dependencies) · [Smells, Refactoring & Legacy Rescue](smells-refactoring-and-legacy.md) (the smells catalog names what this theme's judgment detects) · [Test Quality](../other/verification/test-quality.md) (tests are code; the same readability bar applies) · [Gates & Metrics](../other/verification/gates-and-metrics.md) (the measurable slice, length, complexity, and lint, is enforced there).
