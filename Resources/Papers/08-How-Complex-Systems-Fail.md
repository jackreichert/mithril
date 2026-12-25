---
title: How Complex Systems Fail
author: Richard I. Cook
year: 1998
category: Paper
focus: Eighteen observations on failure in complex systems; why root cause is the wrong question
---

# How Complex Systems Fail — Richard I. Cook (1998)

A short essay from the Cognitive Technologies Laboratory, University of Chicago. There is no single journal DOI. The text the author posted is at <https://how.complexsystems.fail/>. Cook lists eighteen observations about systems that are hazardous by nature and heavily defended: transportation, medicine, power, and the software that runs them. The essay is the theory under blameless postmortems. A postmortem that still crowns one root cause has not used it. Listed for the operability theme. Skill integration follows.

The sentences below are a paraphrase of each observation, for orientation. They are not a substitute for the essay, and they are not a checklist to paste into an incident template.

| # | Observation | In one sentence |
|---|-------------|-----------------|
| 1 | Complex systems are intrinsically hazardous systems. | The hazard is in the work itself, which is why the defenses exist. |
| 2 | Complex systems are heavily and successfully defended against failure. | Technical, human, and organizational layers normally steer operations away from accidents, which is why the system usually works. |
| 3 | Catastrophe requires multiple failures. | An overt accident is a combination of small failures, each necessary and none sufficient alone. |
| 4 | Complex systems contain changing mixtures of failures latent within them. | Latent flaws are normal, they move as the system changes, and cost limits how many are removed in advance. |
| 5 | Complex systems run in degraded mode. | The system is already operating with flaws. Redundancy and people keep it inside bounds, so "it was already broken" is the usual state. |
| 6 | Catastrophe is always just around the corner. | The potential for a catastrophic outcome is a property of the system, not a gap the next control deletes. |
| 7 | Post-accident attribution to a root cause is fundamentally wrong. | Isolating one root cause answers a need to blame a local event. It is not a technical account of a combination. |
| 8 | Hindsight biases post-accident assessments of human performance. | Knowing the outcome makes the path look obvious. It was not obvious to the people who only had the view from before. |
| 9 | Human operators have dual roles. | The same people are pressed to produce and to prevent failure, at the same time. Outsiders tend to see only one of those roles. |
| 10 | All practitioner actions are gambles. | Actions are taken under uncertainty. A success is a gamble that paid, not proof the outcome was determined. |
| 11 | Actions at the sharp end resolve all ambiguity. | The organization leaves production pressure and acceptable risk ambiguous. The person at the sharp end resolves that ambiguity by acting. |
| 12 | Human practitioners are the adaptable element. | People restructure work, move resources, and open recovery paths in ways the design did not write down. |
| 13 | Human expertise is constantly changing. | The system contains experts and trainees at once, because expertise is always being replaced. |
| 14 | Change introduces new forms of failure. | Removing frequent small failures, especially with new technology, can open rarer and larger ones that are hard to see beforehand. |
| 15 | Views of cause limit the defenses against future events. | A remedy aimed at the last human act adds coupling and misses the next accident, which will not be the same combination. |
| 16 | Safety is a characteristic of systems, not of their components. | Safety is an emergent, changing property of the whole. It is not a part you can buy and install. |
| 17 | People continuously create safety. | Moment-to-moment adaptations, mostly ordinary ones, are what keep operations inside tolerable bounds. |
| 18 | Failure-free operations require experience with failure. | Operators need a calibrated sense of the edge. Hiding all contact with failure also hides the cues that prevent it. |

## What to take into an incident review

- Ask for the combination, the latent flaws that were already there, and the production pressure the operator was also satisfying. A single "root cause" line is the finding Cook says is the wrong question.
- Hindsight language ("they should have seen it") is itself a bias to mark, not a conclusion.
- A change that removed a familiar small failure needs a look at the new failure it may have opened. Observation 14 is the one to pair with a migration, a new safety interlock, or a cleanup that deletes an old check.
- People creating safety (17) is why a postmortem that treats the operator as the broken component throws away the adaptation that usually keeps the system up.

## Limits

The essay draws on medicine and other hazardous industries. It does not name SLOs, error budgets, or trace ids. SRE supplies those mechanisms. Cook supplies the reason a blameless writeup still fails if it ends at one cause. It is also not Agans. Agans is how you hunt one defect you can reproduce. Cook is how you talk about a system that fails only when several small things line up.

## Pairs with

- [Site Reliability Engineering](../Books/Performance-Reliability/33-Site-Reliability-Engineering.md) — blameless postmortems, the practice this essay justifies.
- [Debugging](../Books/Performance-Reliability/48-Debugging.md) — the method for a single reproducible defect.
- [Release It!](../Books/Domain-Systems-Design/13-Release-It.md) — containment when the combination starts.
- Theme [Performance and operability](../Themes/systems-design/performance-and-operability.md).
