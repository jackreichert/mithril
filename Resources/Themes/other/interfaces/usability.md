# Usability: Obvious Interfaces, Tested with Users

> **Other · Interfaces.** Making important tasks easy to discover, understand, complete, and recover through clear interaction design and direct observation of representative users. **Skill:** [`skills/usability.md`](../../../../skills/usability.md) · agent `mithril-usability`.

## The idea in one paragraph

Usability asks whether a person can finish the intended task without avoidable confusion, delay, or error. Krug's named rule is "don't make me think": conventions, hierarchy, labels, visible state, and information scent keep attention on the goal instead of on decoding the page. The mix-up is to treat that heuristic, or a WCAG pass, as a fact about users. An interface can meet the accessibility floor and still be confusing, or feel easy and still exclude a keyboard or assistive-technology user. The check is to watch representative people try a realistic task, fix the smallest blocking failure, and test again. Skip that loop and the team can win the argument while the user cannot finish the task.

## The arc

- **Design for actual behavior** (*Don't Make Me Think*, chs. 1–2). People scan, satisfice, and muddle through. They will not study the page the way the author hopes. Make the right guess recognizable at a glance, and make a wrong guess easy to undo.
- **The model under the heuristic** (*The Design of Everyday Things*, the 1990 paperback of the 1988 book). This file uses "affordance" for the perceived and actual properties that clue an action, and it does not contain the later signifier correction. A review that needs that later vocabulary must say the word is not in this file. The gulf of execution is the gap between the intention and the actions on offer, and the gulf of evaluation is the effort to tell whether the intention was met. A slip is the right goal carried out wrong, a mistake is the wrong goal, and Krug remains the web heuristic and the test loop.
- **Make structure visible** (chs. 3–7). People move at billboard speed, so conventions, hierarchy, and controls that look clickable do the work. Cut words that compete with the task, and keep identity, location, and a way home visible. Several mindless choices beat one click that requires thought. If the first page cannot say what the product is, the rest of the path is a building with no name on the door.
- **Respect the whole interaction** (chs. 10–12). A phone adds a small screen, touch, and no hover. It does not cancel the rules, and the cues for an action still have to be visible. Goodwill drops when information is hidden, an error is punished, or help cannot be found. Start with the markup that already confuses everyone, and do not treat a clean automated report as a test with disabled users.
- **Observe instead of debating** (*Don't Make Me Think*, chs. 8–9). A team argument about what "most people" want is not evidence. A usability test watches one person try a task. A focus group collects opinions and past experience, which is a different method.
- **Make testing routine** (*Rocket Surgery Made Easy*). Test a few participants on a fixed rhythm, debrief the same day, and fix the most serious problems before the next round. The smallest change that removes the observed cause is the next experiment, and then you test again. A large study saved for the end often arrives after the decisions it could have changed.
- **Match evidence to the claim.** A few sessions can show why a task breaks. They do not estimate how many people in the population hit that break. They also do not prove that one design outperforms another. Prevalence and a controlled comparison need a stronger study.

## Key concepts

- **Self-evidence.** Labels, affordances, and visible state make the next action understandable without decoding the designer's intent. In this file, an affordance is the perceived and actual properties that clue the action. The later word "signifier" is not in this file.
- **Scanning and satisficing.** Users take the first plausible path. They do not build a complete model of the page. Hierarchy and information scent carry that path.
- **Orientation.** The user can see what this is, where they are, which routes exist, what state they are in, and how to go back safely.
- **Task-based testing.** Participants attempt realistic goals with a visible done state. A neutral facilitator does not teach the path.
- **Evidence ladder.** A repeated observed breakdown outweighs a heuristic concern. A heuristic concern outweighs personal taste. A few sessions, and analytics alone, do not establish how common a problem is or what caused a metric to move.
- **Iterative repair.** Fix blocking and repeated problems first. Use the smallest change that addresses the cause. Test that change again.

## Tensions and judgment calls

- **Conventions vs. innovation.** Familiar behavior costs less thought. A novel interaction can earn its learning cost when it creates substantial task value and is tested with its audience.
- **Fewer clicks vs. easier choices.** Path length is not the metric that governs. Several obvious, reversible choices can beat one dense or ambiguous decision.
- **Broad recruiting vs. representative recruiting.** Loose recruiting finds many general failures cheaply. Specialized domains, accessibility needs, language, risk, and expert workflows need a closer match to the people who will actually do the task.
- **Qualitative speed vs. quantitative confidence.** A few sessions are a good way to find causes and to try a fix. A controlled comparison, a prevalence estimate, or a high-consequence decision needs a stronger research design.
- **Minimal fix vs. systemic redesign.** Prefer the smallest correction that removes the observed obstacle. Choose a larger redesign when repeated failures show a broken mental model or a broken information architecture.

## Sources

- [**Don't Make Me Think, Revisited** — Krug](../../../Books/Usability/45-Dont-Make-Me-Think-Revisited.md). Scanning, visual hierarchy, navigation, concise content, mobile use, goodwill, accessibility, and inexpensive testing.
- [**Rocket Surgery Made Easy** — Krug](../../../Books/Usability/46-Rocket-Surgery-Made-Easy.md). Recruiting, tasks, facilitation, observation, the same-day debrief, and the fix-and-retest loop. The note has no local PDF.
- [**The Design of Everyday Things** — Norman (1988; 1990 Currency paperback)](../../../Books/Usability/49-The-Design-of-Everyday-Things.md). Affordances as perceived and actual properties, the gulfs of execution and evaluation, mapping, feedback, constraints, conceptual models, and slips versus mistakes. The later signifier correction is not in this file.
- [**WCAG 2.2**](../../../Standards/09-WCAG.md). The accessibility floor. A usability review complements it and does not replace it.
- [**Specification by Example**](../../../Books/Testing/28-Specification-by-Example.md). A concrete goal and an observable outcome, which help turn product intent into a task a participant can fail.

## What the skill encodes

- [ ] Primary tasks and actions are discoverable from hierarchy, labels, and affordances.
- [ ] Navigation and state answer where the user is, what is available, and how to recover.
- [ ] Copy supports decisions without needless words, internal jargon, or hidden consequences.
- [ ] Feedback, errors, defaults, and reversibility preserve confidence and user control.
- [ ] Findings distinguish observed evidence, heuristic risks, and subjective preference.
- [ ] User testing uses representative-enough participants, realistic tasks, neutral facilitation, and an explicit fix-and-retest loop.
- [ ] Accessibility issues route to `mithril-accessibility`. Consequential research claims route to stronger methods when lightweight testing cannot support them.

## Connects to

[Accessibility](accessibility.md) (whether diverse users can operate the interface) · [Specification](../verification/specification-by-example.md) (task goals and observable outcomes) · [Professional Discipline](../practice/professionals-discipline.md) (short evidence loops and replanning) · [Code Review](../verification/code-review.md) (UI review findings grounded in consequences rather than taste).
