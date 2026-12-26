# Code Review: The Human Gate

> **Other · Verification.** The discipline of judging a change — what to look at first, what standard to hold it to, and the author's half of the bargain. The theme behind the framework's own reviewing conduct. **Skill:** [`skills/review.md`](../../../../skills/review.md) · agent `mithril-review`.

## The idea in one paragraph

A review goes wrong when the first argument is about formatting, or when nobody can say what is good enough to ship. Google's public guides name the standard and the order. A change ships when it definitely improves the overall code health of the system, even if it is not perfect. Look at design first, then functionality, complexity, and tests, and only then names, comments, and style. The mix-up is to treat Bacchelli and Bird and Sadowski and colleagues as one claim, or to treat a logged median of 24 lines as the public guide's size advice. Ownership, readability, and that median stay unencoded. If a contract settled the design outside the diff, a blocking design finding needs the diff to contradict that contract. Demanding perfection blocks progress and teaches authors to batch unreviewable changes, and a rubber stamp lets health decay one approval at a time.

## The arc (how the ideas build)

- **The standard** (*The Standard of Code Review*): Approve a net improvement over the current code, not a perfect change. "I would not have done it this way" is not a blocking finding. "This makes the system harder to change" is. Small improvements that keep landing beat a gate that waits for perfection.
- **The priority order** (*What to Look For in a Code Review*): The order is design, then functionality, then complexity, then tests, then naming, then comments, then style, then documentation. A design objection makes the later comments a waste of both people's time. The skill's severities, Critical, Important, and Minor, follow that ladder, and style does not block.
- **Complexity means you cannot understand it quickly**: That includes speculative complexity, behavior nobody needs yet and generality no caller uses. The reviewer is the check on over-engineering, because the author is attached to the abstraction. That check is the restraint in the design patterns guide, applied by a second reader.
- **Tests get reviewed as code**: Ask whether they exist, whether they would fail on a real regression, and whether they assert behavior. Those questions are the test quality guide's pillars, applied to the diff. A test that cannot fail is a design finding dressed up as thoroughness.
- **The author's duties** (*The CL Author's Guide*): Keep the change to one concern, and write a description that says why. About 200 lines is this note's sweet spot, and the note does not state a 400-line cutoff. Put refactoring and a behavior change in separate commits, the two-hats rule from the smells, refactoring, and legacy rescue guide. Answer every comment with a fix or a reason.
- **Conduct that scales** (*Software Engineering at Google*): Chapter 9 separates a quality comment from an owner's approval and from readability certification, and chapter 2 says the criticism is about the change. Explain why, mark optional polish with "Nit:", and treat a stuck review as a delay with a cost. Knowledge transfer is an output in the Microsoft study, not a side effect.
- **What the studies measured** (Bacchelli and Bird 2013; Sadowski and colleagues 2018): At Microsoft, people say they review to find defects, the comments deliver fewer defect finds than that, and understanding the change is the bottleneck their tools barely support. At Google, understandability came first and bugs were welcome but not foremost, on about 9 million changes with a median of 24 lines, one reviewer under ownership and readability, and under four hours end to end, with small changes getting first feedback sooner. All 44 respondents called review valuable, and only 2 of 44 said one recent change's comments found a bug, a count of replies rather than a defect rate. The median is an observation, not the public guide's advice of about 200 lines, and interviews split on design, so a blocking design finding needs the diff to contradict a contract settled outside the review, while ownership, readability, and the median stay unencoded.
- **Calibrated findings** (the framework's own addition): A finding carries confidence, including the review skill's threshold of at least 80 for an assertion of fact, and a severity from the ladder. The comment includes a concrete fix. "This might be wrong," with no failure scenario, is noise wearing a badge.

## Key concepts & frameworks

- **Net-positive standard.** Approve when the codebase is better with this change than without it.
- **The priority ladder.** Design, then functionality, then complexity, then tests, then naming, then comments, then style. Severity follows that altitude.
- **Change-size discipline.** The author's guide note says about 200 lines is the sweet spot. One concern per change. A refactor is not a behavior change. The note does not add a 400-line threshold.
- **Speculative complexity as a reviewable defect.** The second reader enforces "you are not going to need it."
- **Nit-prefixing and confidence scoring.** Optional polish is labeled. Assertions of fact have to clear a threshold.
- **Review as knowledge transfer.** The review record is documentation of why. A terse approval teaches nothing.
- **Understanding is the bottleneck** (Bacchelli & Bird). Defect finding is the stated motive. The comments show a harder limit. Listed. Not yet a checklist item.
- **Ownership and readability** (Sadowski et al.). Who may approve is a fact about the tree and the language. Listed. Not yet a checklist item.

## Tensions worth keeping

- **Defect finding ⇄ understandability.** Bacchelli and Bird: people say they review to find defects, and understanding the change is where that fails. Sadowski et al.: at Google the foremost reason for introducing review was code other people could understand, and defect finding was welcome but not the center. These are different claims. Both treat understanding as load-bearing. Neither result is a license to skip a real defect, and neither is a defect-yield rate for every team.
- **Design first ⇄ design belongs elsewhere.** The public rubric starts with design. The Google study's interviews record teams who want the design settled before review and teams who want it argued inside the review. The skill still starts with design. If the contract settled design outside the diff, a blocking design finding needs the diff to contradict that contract.
- **About 200 lines ⇄ a median of 24.** The author's guide's size advice is about 200 lines for a change a reviewer can actually read. The Google logs' median change is 24 lines, with one reviewer often enough under ownership and readability. The median is an observation, not that size advice. Copying the median without those gates is not what the paper claims. Flagging an oversized diff is still what the skill does.

## The sources

- ★ [**Code Review Developer Guide** (Google)](../../../Articles/Google-Engineering/01-Code-Review-Developer-Guide.md). The umbrella doctrine, and the net-positive standard.
- ★ [**What to Look For in a Code Review** (Google)](../../../Articles/Google-Engineering/02-What-to-Look-For-in-a-Code-Review.md). The priority ladder, dimension by dimension.
- [**The CL Author's Guide** (Google)](../../../Articles/Google-Engineering/03-The-CL-Authors-Guide.md). Small changes, descriptions, and the author's half. About 200 lines is the sweet spot in this note.
- [**Software Engineering at Google** (Winters et al.)](../../../Books/Engineering-Culture-Process/18-Software-Engineering-at-Google.md). Review as culture and knowledge-sharing at scale. Chapter 9 separates quality, ownership, and readability.
- [**The Clean Coder** (Martin)](../../../Books/Clean-Architecture-Trilogy/09-The-Clean-Coder.md). The professional posture the reviewer and the author both owe the work.
- [**Expectations, Outcomes, and Challenges of Modern Code Review** (Bacchelli & Bird)](../../../Papers/05-Expectations-Outcomes-and-Challenges-of-Modern-Code-Review.md). Understanding the change is the bottleneck. The paper does not measure reviewers who execute the change.
- [**Modern Code Review at Google** (Sadowski et al.)](../../../Papers/18-Modern-Code-Review-A-Case-Study-at-Google.md). Understandability as the origin, ownership and readability as the gates, a median of 24 lines, and one reviewer. The skill encodes the design-contract guard. Ownership, readability, and the median stay unencoded.
- [**Making Wrong Code Look Wrong** (Spolsky)](../../../Articles/Joel-Spolsky/05-Making-Wrong-Code-Look-Wrong.md). A naming convention that makes one bug class visible on the line. The naming clause lives in code quality. This review skill does not apply it.

## What the skill encodes (operational checklist)

- [ ] Findings ordered and severity-weighted by the ladder: design objections first, style never blocking.
- [ ] If the review contract says the design was settled outside the diff, a blocking design finding needs the diff to contradict that contract.
- [ ] The verdict applies the net-positive standard. Explicit SHIP IT / NEEDS WORK / SIGNIFICANT ISSUES, not vibes.
- [ ] Oversized or multi-concern diffs flagged as review-quality risks in their own right (with the split suggested).
- [ ] Refactoring mixed with behavior change → finding (unreviewable and unbisectable).
- [ ] Speculative generality and unneeded configurability flagged as complexity findings now.
- [ ] Necessity asked of every new mechanism: the nearest existing config, flag, helper, or hook is named and shown not to cover the case; a finding needs a verified alternative.
- [ ] Tests in the diff reviewed for would-actually-fail, not just presence.
- [ ] Every finding: principle cited, concrete fix proposed, confidence carried; "Nit:" on the optional.
- [ ] Comments address the code; explanations teach the why (source-linked when the canon has one).

## Connects to

[The Professional's Discipline](../practice/professionals-discipline.md) (review audits what pre-flight should have produced) · [Readable Code](../../code-quality/readable-code.md) + [Architecture](../../systems-design/architecture-boundaries-and-resilience.md) (the substance behind the ladder's top rungs) · [Gates & Metrics](gates-and-metrics.md) (everything mechanical is delegated there, keeping humans on judgment) · [Smells, Refactoring & Legacy Rescue](../../code-quality/smells-refactoring-and-legacy.md) (the two-hats rule, enforced at the pull request).
