# Code Review: The Human Gate

> **Other · Verification.** The discipline of judging a change — what to look at first, what standard to hold it to, and the author's half of the bargain. The theme behind the framework's own reviewing conduct. **Skill:** [`skills/review.md`](../../../../skills/review.md) · agent `mithril-review`.

## The idea in one paragraph

Two studies sit under the doctrine, and they do not agree on what review is for. Bacchelli and Bird (2013), at Microsoft, found that finding defects is the main reason people say they review, that the comments deliver fewer defect finds than that expectation, and that understanding the change is the bottleneck. Sadowski, Söderberg, Church, Sipko, and Bacchelli (2018), at Google, report an origin story in which understandability was the foremost reason and finding bugs was welcome but not foremost. Their logs, about 9 million reviewed changes, show a median of 24 lines modified, a median of one reviewer, and a median process under four hours, under explicit ownership and readability rules. All 44 survey respondents said review at Google is valuable. Only 2 of the 44 said the comments on one recent change had found a bug. That is a count of replies, not a defect rate. The public guides remain the ladder and the net-positive bar. One interview result is encoded: if the contract says the design was settled outside the diff, a blocking design finding needs the diff to contradict that contract. Ownership, readability, and the median of 24 lines stay unencoded. Google's engineering-practices guides — the closest thing the industry has to a tested, published review doctrine — settle the two questions every review stumbles on. *What standard?* **A change ships when it definitely improves the overall code health of the system, even if it isn't perfect** — reviewers who demand perfection block progress and teach authors to batch changes into unreviewable lumps; reviewers who rubber-stamp let health decay one approval at a time. *What order?* **Design first** — is this change a good idea, does it belong here, does it integrate sanely — because a beautifully-named, well-tested implementation of the wrong design is wasted effort compounding; then functionality (does it do what the author intended, and is that good for users), then complexity (can a future maintainer understand it — over-engineering is flagged *now*, not when the speculative generality rusts), then tests (real ones, that would fail), and only then naming, comments, and style — with mechanical style delegated to linters and gates (Theme 13) so humans never argue about tabs. The author's half (the CL Author's Guide): **small changes** — ~200 lines is the sweet spot and beyond ~400 review quality collapses — one concern per change, refactors never mixed with behavior changes, and a description that states *why*. The framework adds calibrated conduct: findings carry confidence, comment on the code never the author, and the verdict is explicit.

## The arc (how the ideas build)

- **The standard** (*The Standard of Code Review*) — net improvement over the current state, not perfection. This single sentence resolves most review stand-offs: "I wouldn't have done it this way" is not a blocking finding; "this makes the system harder to change" is. Continuous small improvement beats gated perfection.
- **The priority order** (*What to Look For in a Code Review*) — design > functionality > complexity > tests > naming > comments > style > documentation. The order is triage: a design objection invalidates everything downstream of it, so raising naming nits on a doomed design wastes both parties' time. The framework's severity model (Critical/Important/Minor) maps onto this ladder.
- **Complexity means "can't understand it quickly"** — including *speculative* complexity: functionality nobody needs yet, generality no caller exercises. The reviewer is the last line of defense against over-engineering, because the author is, by construction, in love with the abstraction (Theme 07's counterweight applied by a second pair of eyes).
- **Tests get reviewed as code** — do they exist, would they actually fail on regression, do they assert behavior (Theme 09's pillars applied in the diff)? A test that can't fail is a design-level finding disguised as thoroughness.
- **The author's duties** (*The CL Author's Guide*) — small, single-concern CLs with honest descriptions; refactoring and behavior change in separate commits (Theme 04's two hats, enforced at the PR boundary); respond to findings with fixes or reasons, not silence. Review latency is a function of CL size before anything else.
- **Conduct that scales** (SE@G's review culture) — comment on the code, not the coder; explain *why* with a principle or a source, not "I prefer"; prefix genuinely optional polish with "Nit:"; unblock fast — a review is a service with an SLA, not an audition. Knowledge transfer is a first-class output of review, not a side effect.
- **What the studies measured** (Bacchelli & Bird 2013; Sadowski et al. 2018) — at Microsoft, understanding the change is the activity the review actually depends on, and tools barely support it. At Google, ownership (an owner of the directory or a parent must approve) and readability (a language certification on the author or a reviewer) are the gates that make one reviewer a policy. The logged median of 24 lines and the public guide's ~200-line sweet spot are different sentences: one is an observation about one codebase, and the other is advice about when review quality collapses. Interviews there also record a split on design: some teams want the design finished before the first review, and others want design discussed in the review. The checklist applies one result from the design split: a blocking design finding needs the diff to contradict a contract that settled design outside the review. Ownership, readability, and the median of 24 stay unencoded.
- **Calibrated findings** (the framework's own addition) — every finding carries confidence (the `review` skill's ≥80 threshold for assertions of fact), severity tied to the priority ladder, and a concrete fix. "This might be wrong" without a failure scenario is noise wearing a badge.

## Key concepts & frameworks

- **Net-positive standard** — approve when the codebase is better with this change than without it.
- **The priority ladder** — design > functionality > complexity > tests > naming > comments > style; severity follows altitude.
- **CL-size discipline** — ~200-line sweet spot, >400 split; one concern per change; refactor ≠ behavior.
- **Speculative complexity as a reviewable defect** — YAGNI enforced by the second reader.
- **Nit-prefixing & confidence scoring** — optional polish labeled as such; assertions of fact held to a threshold.
- **Review as knowledge transfer** — the review record is documentation of *why*; terse LGTMs teach nothing.
- **Understanding is the bottleneck** (Bacchelli & Bird) — defect finding is the stated motive; the comments show a harder limit. Listed. Not yet a checklist item.
- **Ownership and readability** (Sadowski et al.) — who may approve is a fact about the tree and the language. Listed. Not yet a checklist item.

## Tensions worth keeping

- **Defect finding ⇄ understandability.** Bacchelli and Bird: people say they review to find defects, and understanding the change is where that fails. Sadowski et al.: at Google the foremost reason for introducing review was code other people could understand, and defect finding was welcome but not the center. Both treat understanding as load-bearing. Neither result is a license to skip a real defect, and neither is a defect-yield rate for every team.
- **Design first ⇄ design belongs elsewhere.** The public rubric starts with design. The Google study's interviews record teams who want the design settled before review and teams who want it argued inside the review. The skill still starts with design. If the contract settled design outside the diff, a blocking design finding needs the diff to contradict that contract.
- **~200 lines ⇄ a median of 24.** The author's guide warns that review quality collapses past a few hundred lines. The Google logs' median change is 24 lines, with one reviewer often enough under ownership and readability. Copying the median without those gates is not what the paper claims. Flagging an oversized diff is still what the skill does.

## The sources

- ★ [**Code Review Developer Guide** — Google](../../../Articles/Google-Engineering/01-Code-Review-Developer-Guide.md) — the umbrella doctrine (and the net-positive standard).
- ★ [**What to Look For in a Code Review** — Google](../../../Articles/Google-Engineering/02-What-to-Look-For-in-a-Code-Review.md) — the priority ladder, dimension by dimension.
- [**The CL Author's Guide** — Google](../../../Articles/Google-Engineering/03-The-CL-Authors-Guide.md) — small CLs, descriptions, the author's half.
- [**Software Engineering at Google** — Winters et al.](../../../Books/Engineering-Culture-Process/18-Software-Engineering-at-Google.md) — review as culture and knowledge-sharing at scale.
- [**The Clean Coder** — Martin](../../../Books/Clean-Architecture-Trilogy/09-The-Clean-Coder.md) — the professional posture the reviewer and author both owe the work.
- [**Expectations, Outcomes, and Challenges of Modern Code Review** — Bacchelli & Bird](../../../Papers/05-Expectations-Outcomes-and-Challenges-of-Modern-Code-Review.md) — understanding the change is the bottleneck. The paper does not measure reviewers who execute the change.
- [**Modern Code Review at Google** — Sadowski et al.](../../../Papers/18-Modern-Code-Review-A-Case-Study-at-Google.md) — understandability as the origin, ownership and readability as the gates, median 24 lines and one reviewer. The skill encodes the design-contract guard. Ownership, readability, and the median stay unencoded.
- [**Making Wrong Code Look Wrong** — Spolsky](../../../Articles/Joel-Spolsky/05-Making-Wrong-Code-Look-Wrong.md) — a naming convention that makes one bug class visible on the line. The naming clause lives in code-quality. This review skill does not apply it.

## What the skill encodes (operational checklist)

- [ ] Findings ordered and severity-weighted by the ladder: design objections first, style never blocking.
- [ ] If the review contract says the design was settled outside the diff, a blocking design finding needs the diff to contradict that contract.
- [ ] The verdict applies the net-positive standard — explicit SHIP IT / NEEDS WORK / SIGNIFICANT ISSUES, not vibes.
- [ ] Oversized or multi-concern diffs flagged as review-quality risks in their own right (with the split suggested).
- [ ] Refactoring mixed with behavior change → finding (unreviewable and unbisectable).
- [ ] Speculative generality and unneeded configurability flagged as complexity findings now.
- [ ] Necessity asked of every new mechanism: the nearest existing config, flag, helper, or hook is named and shown not to cover the case; a finding needs a verified alternative.
- [ ] Tests in the diff reviewed for would-actually-fail, not just presence.
- [ ] Every finding: principle cited, concrete fix proposed, confidence carried; "Nit:" on the optional.
- [ ] Comments address the code; explanations teach the why (source-linked when the canon has one).

## Connects to

[The Professional's Discipline](../practice/professionals-discipline.md) (review audits what pre-flight should have produced) · [Readable Code](../../code-quality/readable-code.md) + [Architecture](../../systems-design/architecture-boundaries-and-resilience.md) (the substance behind the ladder's top rungs) · [Gates & Metrics](gates-and-metrics.md) (everything mechanical is delegated there, keeping humans on judgment) · [Smells, Refactoring & Legacy Rescue](../../code-quality/smells-refactoring-and-legacy.md) (the two-hats rule, enforced at the PR).
