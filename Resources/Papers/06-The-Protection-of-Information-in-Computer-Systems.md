---
title: The Protection of Information in Computer Systems
authors: Jerome H. Saltzer, Michael D. Schroeder
year: 1975
category: Paper
focus: Eight design principles for protecting information
---

# The Protection of Information in Computer Systems — Saltzer & Schroeder (1975)

Proceedings of the IEEE, vol. 63, no. 9, pp. 1278–1308, September 1975. DOI 10.1109/PROC.1975.9939. The paper is a survey of protection in multi-user systems, written when "protection" meant keeping one user's program from reading another's. The part this library keeps is the design principles. Later checklists (least privilege, deny by default, usable security, tamper-evident logs) are applications of this list, not replacements for it. Listed for the security theme. Skill integration follows.

## The eight principles

The paper presents these eight as the design principles. Each line below is the idea in review language, not a quotation.

1. **Economy of mechanism.** Keep the protection mechanism small enough to review and to get right. A guard that nobody can understand is a guard that has a hole.
2. **Fail-safe defaults.** The default decision is denial. Access is an explicit grant. A missing rule must not mean "allow."
3. **Complete mediation.** Every access is checked against the authorization that is true now. A check performed once, then cached while the world changes, is not mediation.
4. **Open design.** The mechanism must not depend on the design staying secret. Keys may be secret. The design should remain sound after it is published.
5. **Separation of privilege.** A sensitive action should require two independent conditions, so one stolen credential or one bug is not enough.
6. **Least privilege.** Every program and every user runs with the smallest set of privileges that job needs, and no ambient authority "because it is inside the network."
7. **Least common mechanism.** Minimize the mechanism shared by all users. A shared mechanism is a shared channel and a shared failure.
8. **Psychological acceptability.** If the protection interface is hard to use correctly, people will route around it. Usability of the control is part of the control.

## Discussed, and not part of the eight

**Work factor.** Estimate how much effort an attack takes, and spend until the attack costs more than the asset. The paper treats this as less dependable than the eight, because attackers and the cost of computation move. A review that says "nobody would bother" is making a work-factor claim and should say so.

**Compromise recording.** Keep a record of breaches that the attacker cannot quietly edit, so detection and recovery are possible. Recording is not prevention. It is the ancestor of the logging requirement in modern review, and the paper does not fold it into the eight.

## What a review can do with this

- A default of allow, a check that is skipped on a second path, or a secret that is the only thing holding the design together, maps to a named principle. Name it.
- Least privilege and fail-safe defaults are already the spine of access-control review. This paper is why those two are not local taste.
- Psychological acceptability is the bridge to usability. A control people bypass is a control the design failed, even when the check itself is correct.

## Limits

The paper's examples are 1970s operating systems, capabilities, and access-control lists. It is not a web threat model, not STRIDE, and not OWASP. Use it for the principles. Use Shostack and the Top 10 for the modern scenarios. Open design is not "publish your keys," and economy of mechanism is not an excuse to skip a check that complete mediation requires.

## Pairs with

- [OWASP Top 10](../Standards/01-OWASP-Top-10.md) and [ASVS](../Standards/02-OWASP-ASVS.md) — the modern risk map and the verification spine.
- [NASA Power of 10](../Standards/04-NASA-Power-of-10.md) — a different constraint set that also shrinks mechanism.
- [Memory safety](../Standards/12-Memory-Safety.md) — one class of hole that economy of mechanism cannot review away inside an unsafe language.
- Theme [Security](../Themes/other/security/security-review.md).
