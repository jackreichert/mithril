---
title: Building Secure and Reliable Systems
author: Heather Adkins, Betsy Beyer, Paul Blankinship, Piotr Lewandowski, Ana Oprea, Adam Stubblefield
year: 2020
category: Security
focus: security + reliability as design-time properties — least privilege, design for understandability, defense in depth, resilience, and recovery
---

# Building Secure and Reliable Systems — Adkins, Beyer, Blankinship, Lewandowski, Oprea, Stubblefield (2020)

Official PDF: `https://landing.google.com/sre/static/pdf/SRS.pdf` returned 404 on 2026-12-25. This note is paraphrased from the official HTML edition Google publishes, not from a third-party copy.

A system that is only reliable against accidents is not reliable, and a system that is only secure until the first outage is not secure. The book treats both as emergent properties of design, implementation, and operations. The adversary is the difference in the threat, not an excuse to keep two unrelated practices.

## Part I — Introductory material

### Ch 1 — The Intersection of Security and Reliability

Reliability work plans for nonmalicious failure: a bad release, a dead disk, a load spike. Security work plans for an opponent who changes tactics after seeing the defense. Both still care about confidentiality, integrity, and availability, and students split those words by department. A stuck microphone can leak a private conversation with no attacker. A memory error can fail an integrity check with no exploit. A botnet and an accidental retry storm can both remove availability. The properties are mostly invisible when they hold, which makes them easy to trade for a faster first launch, and expensive to bolt on once the design has frozen. Simplicity makes the system assessable. Evolution, logging, crisis response, and recovery are shared machinery, because perfect prevention is not a plan. The consequence of treating them as late features is a rewrite conducted during the incident.

### Ch 2 — Understanding Adversaries

Every attack traces back to a person with a goal, even when the immediate tool is a script. Hobbyists, vulnerability researchers, criminals, activists, insiders, and governments do not want the same thing and will not spend the same effort. Criminals tend to take the cheapest path that pays. A nation-state may spend heavily on a specific target. An insider already holds trust, including contractors and people near an employee's machine. Automated scanning makes the cheap path constant. Students model "the hacker" as one skill level and then either underbuild or copy a nation-state control catalog onto a low-value service. Motivations decide which paths are worth closing. Kill chains and catalogs such as ATT&CK describe steps; they do not replace a judgment about who would bother. The consequence of a generic adversary is a defense that misses the actor you actually have, especially the insider whose access was designed as convenience.

## Part II — Designing systems

### Ch 3 — Case Study: Safe Proxies

Dangerous administrative actions often sit behind tools that were built for speed: a command-line client with broad credentials, pointed straight at production. Changing every server to grow an audit log and a second-person check is slow, and many of those servers already exist. A safe proxy sits on that path and adds the missing controls without rewriting the target: authentication, a narrow command surface, multi-party approval, and a log of what was asked. Google's tool proxy is the worked case for CLI operations that can turn machines off or select the wrong scope. Students hear "proxy" and think of a performance cache or a TLS terminator. This proxy is a policy enforcement point for human power. It is a cost-effective retrofit, and it is weaker than designing the small API in the first place. The consequence of leaving powerful tools with direct credentials is that one typo or one stolen laptop becomes a fleet-wide change.

### Ch 4 — Design Tradeoffs

Feature requirements say what a user can accomplish. Security and reliability are mostly emergent: no single function implements them, and tests of the happy story do not prove them. They also collide with cost, launch date, and each other. A payment flow makes the collision concrete. Card data is a burden you may not want to hold; sending it to a specialist so it never rests on your systems can be the better design. A framework that builds in authentication, authorization, and operational defaults can make the safe path the fast path, so the apparent conflict with velocity shrinks over the life of the project. Students treat "we will add security after we have users" as a sequencing choice with a constant price. Early omissions compound into an architecture that cannot be patched cheaply. The consequence is a team that ships a quick first version and then spends its sustained velocity on incidents and retrofits.

### Ch 5 — Design for Least Privilege

Least privilege means every credential can do only the job in front of it, and zero trust means the network location is not that credential. Small APIs are how you get there: a caller that can "run this update" cannot also "shell into the box." Classify actions by the damage they can do, then add auditing, temporary access, multi-party authorization, and a tested breakglass path for when the control itself is what has failed. The configuration-distribution example walks the same need from a wide POSIX login down to a purpose-built receiver. Students confuse least privilege with "we use groups" or with making daily work painful. A denial you cannot diagnose, and a breakglass nobody has drilled, will be bypassed. The consequence of a wide credential is that one compromise or one mistake has the blast radius of the whole role. The cost is more machinery and a culture that must tolerate friction on dangerous actions.

### Ch 6 — Design for Understandability

Understandability here means a competent person can predict operational behavior and can state invariants that stay true even when the environment misbehaves. An invariant the system does not enforce is a hope. Complexity is the enemy because hidden interactions are where both outages and exploits live. Break the system into pieces with a clear responsibility, put security and reliability requirements in a place one team owns, and make identities, authentication, and boundaries explicit. Application frameworks help when they centralize the cross-cutting rules so every service does not reinvent them badly. Students equate "understandable" with "I can read this function." A readable function inside an implicit trust boundary is still a system you cannot analyze. The consequence is a review that passes line by line and misses the path that violates the property you thought was always true.

### Ch 7 — Design for a Changing Landscape

The vulnerability, the dependency, and the external demand will change after launch. Design the change itself as a small, documented, reversible step, and design the system so that frequent rebuilds, automated tests, containers, and smaller services make that step ordinary. A zero-day needs a different clock than a long-term hardening project or a compliance demand, and a plan that assumed one speed fails when the scope grows, as it did when a single library bug suddenly touched a huge dependency tree. Students treat patching as an operations queue separate from architecture. If the only way to rotate a key or ship a fix is a special project, the window of exposure is the design. The consequence of a system that can only change slowly is that the safe response arrives after the attacker, or the rushed response causes the outage.

### Ch 8 — Design for Resilience

Assume a layer fails. Defense in depth asks for another layer with a different weakness, not a second copy of the same check. Then decide how the system should degrade: which failures are cheap, which mechanisms may fire automatically, and which must not, because a bad automatic response can amplify the incident. Blast radius is a design choice. Separate by role, by place, and by time so one bad change does not land everywhere at once. Failure domains are independent copies, and their value depends on whether they share a fate through a dependency. Keep validating that the layers still work. Students say "we have redundancy" when they have two replicas behind one credential, one region-pair, or one configuration push. The consequence is a single fault that looks like a total outage, or a safety mechanism that was never fired until the day it made things worse.

### Ch 9 — Design for Recovery

Recovery has to work for random faults, operator mistakes, software defects, and malicious action. The design goal is to return to a known intended state quickly, with policy still in the way of a reckless restore. Wall-clock time is state you often cannot rewind, so a recovery that depends on "what the clock says now" can fail in the lab and in the crisis. Rollbacks are a trade: the previous binary may be reliable and still vulnerable. Revocation has to be an explicit operation, not a hope that the old credential will age out. Emergency access must exist and must itself be controlled, logged, and practiced. Students treat recovery as "redeploy and see." If you do not know the intended bytes, you can restore the attacker along with the service. The consequence of an untested recovery path is that the first real use is the incident, when speed and mistakes both peak.

### Ch 10 — Mitigating Denial-of-Service Attacks

A denial-of-service attack is an attempt to exhaust something the defender pays for: bandwidth, CPU, memory, a lock, a downstream quota. The attacker's strategy is to find the cheapest request that creates the most expensive work. The defender's strategy is to make that exchange unfavorable and to keep serving the users who matter while doing it. That means an architecture you can actually shed load from, services that fail in a controlled way, monitoring that sees the attack, and a mitigation system you do not invent during the flood. Some of the worst attacks are self-inflicted: a client retry storm, or a user behavior the product encouraged. Students equate DoS with a giant external botnet and miss the retry loop in their own SDK. The consequence is a mitigation that blocks the internet while the internal retry policy keeps the service down.

## Part III — Implementing systems

### Ch 11 — Case Study: Designing, Implementing, and Maintaining a Publicly Trusted CA

A publicly trusted certificate authority fails in public: a bad issuance is a platform incident, not an internal bug. Google's case walks the decision to build rather than buy, then the choices that keep the authority understandable. Language and structure matter because a complex issuance path hides invariant breaks. Third-party and open-source components are part of the trusted computing base and have to be chosen and constrained on purpose. Testing, protection of the key material, and strict validation of the data that will be signed are the ongoing work, not a launch checklist. Students treat a CA as a feature that "issues certs" and focus on the protocol. The hard object is the key and the rules about what may ever be signed with it. The consequence of an understandable-looking system with a sloppy issuance path is a trusted signature on the wrong name.

### Ch 12 — Writing Code

Training does not stop the same bug class from returning in a large code base. Put the rule in a library or framework whose API cannot express the bug. A SQL string type that only accepts already-trusted fragments, or an HTML type that only accepts already-sanitized markup, moves injection from "remember to escape" to "the type checker rejects the mistake." The same idea applies to reliability: safe defaults, strong types, and straightforward control flow. Deep nesting, speculative generality, and unpaid structural debt make the next safe change harder. Students hear this as "use a linter." A linter warns; a type that cannot hold the dangerous value removes the path. The consequence of relying on review to catch injection, XSS, and resource bugs is that the one missed call site is the incident.

### Ch 13 — Testing Code

Different bug classes are visible to different tests. Unit tests lock invariants and push the design toward code that can express them. Integration tests check the boundary where units lie about their neighbors. Dynamic analysis and fuzzing throw unexpected inputs at parsers and privileged paths, and they have to run continuously or the new code is never in the corpus. Static analysis belongs in the developer workflow, not in a yearly scan. Formal methods are for the small set of properties where a proof is cheaper than another production failure. Students pick one technique and call the system tested. A green unit suite says nothing about an unfuzzed decoder or an integration path nobody composed. The consequence is a release process that is confident and blind to the class of bug it never asked a tool to find.

### Ch 14 — Deploying Code

The deploy pipeline is an attack surface and a reliability surface. The threat is not only a bad commit. It is a binary that is not the reviewed source, a configuration drift, a stolen build credential, or a deploy tool that will ship whatever it is handed. Require review, automate the boring steps so they are consistent, and verify the artifact rather than trusting the person who clicked the button. Treat configuration as code. Stronger controls add provenance, verifiable builds, a choke point that enforces policy, and a check after the bits are live. Keep a breakglass path and make its errors actionable or people will route around the control. Students think code review is the security boundary. Review does not attest what ran. The consequence of an unverified pipeline is that the attacker's, or the cache's, binary is what production executes.

### Ch 15 — Investigating Systems

Debugging assumes the system is trying to tell the truth and failing by accident. A security investigation assumes the opposite may be true: logs edited, tools trojaned, the investigator watched. You still use debugging discipline, and you add requirements on the evidence. Logs that matter must be immutable against the attacker who is the subject of the log, retained long enough to be useful, and designed with privacy so the investigation does not become a second breach. Someone has to pay for that volume. Access used to debug production has to be reliable during the incident and narrow enough that the debugger is not a new superuser. Students treat logging as a printf they can grep on one host. The consequence of a mutable, partial, or unreadable log is an investigation that ends in a story instead of a finding.

## Part IV — Maintaining systems

### Ch 16 — Disaster Planning

A disaster is any event your normal operations cannot absorb, including a compromise, a widespread bug, and a test you chose to run on yourself. Waiting to invent the response team, the severity scale, and the authority to act guarantees a slow first hour. Name roles, write a charter, define when the incident team engages, and prepare playbooks and access before you need them. Then test. A tabletop finds gaps cheaply. A production drill and a red team find different gaps. Google's disaster-recovery testing, including drills of emergency access, exists because an untested control is a rumor. Students write a plan and call the work done. The plan rots as systems change, and people who have never opened the breakglass fail it under stress. The consequence is a document that does not describe the organization that shows up.

### Ch 17 — Crisis Management

The first decision is whether this is a crisis, and whether it is a compromise rather than a bug. Those are different modes: a normal outage wants wide technical help, and a compromise may require operational security so the response does not tip the attacker. Panic is the failure mode of the first hour, so command, roles, and a way to parallelize work come before clever debugging. Handovers have to transfer the state of the investigation or the next shift repeats the first shift. Morale is operational, because exhausted people invent certainty. Communications fail by hedging until nobody knows what was meant, or by briefing the wrong depth to the wrong audience. Students import a chat channel and call it incident command. The consequence is duplicated work, a leaked response, or a fix that never had an owner.

### Ch 18 — Recovery and Aftermath

Recovery is a scoped project, not the moment the dashboard turns green. Decide what "recovered" means, quarantine affected assets, rebuild or upgrade what you cannot trust, sanitize data, and rotate credentials and secrets that may have left. A backup that still contains the attacker, or a secret that still works, is not a recovery. Only then does the postmortem make sense, because the lesson is about how the attacker or the fault persisted, not only about how the page started. The examples run from a compromised cloud instance to phishing at scale to a targeted intrusion with a long rebuild. Students equate recovery with restore-from-backup. The consequence is a service that is up and still occupied, or a clean rebuild that preserved the stolen key.

## Part V — Organization and culture

### Ch 19 — Case Study: Chrome Security Team

Chrome's security effort is a product function, not a late review. The team treats security as something the engineers who ship the browser own, aims the product at helping users move through a hostile web, and treats speed as a security property because a patch that is late is a window. Defense in depth is how they expect single layers to fail. Transparency and an external research community are part of finding bugs the internal team will miss. Students picture a security team as a veto at the end of a launch, or as the only people allowed to think about attacks. Both pictures leave the people who change the code uninvolved. The consequence of slow, closed, end-loaded security is a browser, or any client, that stays vulnerable in the only place users actually are: the last version they are running.

### Ch 20 — Understanding Roles and Responsibilities

If security and reliability belong to a specialist team alone, everyone else will route around them or wait for them. Specialists still matter. They hold techniques most product engineers do not practice, and embedding them next to the teams who ship is how that knowledge moves. Certifications and coursework are not a substitute for that proximity. Blue teams and red teams exercise different questions. External researchers see what an internal review culture has stopped seeing. Students hear "security is everyone's job" as "we do not need specialists," or hear a hiring plan as "the new team owns the risk." The consequence of either reading is a gap: no one with the skill, or a skilled team that learns about the design after it has shipped.

### Ch 21 — Building a Culture of Security and Reliability

Culture is the set of defaults people do not argue about. A healthy one makes the safe and operable path the ordinary path, reviews changes, stays aware of incidents without theater, and can say yes to a reasonable request by helping build it safely. It assumes failure will happen, and it refuses heroics that only work once. You do not get that by slogan. Align the incentive on the project with the outcome you want, reduce the fear of raising a risk, make safety nets normal, and make the secure tool the usable tool. Overcommunicate. Build empathy across roles, including by trading places for a while. Leadership changes its mind when the case fits how it already makes decisions, and not every battle is worth the escalation. Students try to copy a culture with a policy PDF. The consequence is compliance behavior until the first deadline, then a bypass.

### Conclusion

The book's claim is that the practices which keep a system safe and the practices which keep it up are largely the same practices, applied with different adversaries in mind. Design, implementation, response, and culture are one lifecycle, and a control that only one of those groups understands will be bypassed by the other. Students leave with two vocabularies, least privilege beside error budgets, and never ask how a rollback reopens a hole or how a breakglass becomes the attack. A team that finishes the book as two checklists, one for the security review and one for the on-call rotation, has kept the split the preface says does not hold. The consequence is an organization that can pass either review and still fail the incident that sits in the overlap: the outage caused by an attacker, or the breach opened by a reliability shortcut.

## Why it belongs in Mithril

- **Security:** least privilege, explicit boundaries, and safe-by-construction APIs are design rules, not scan findings.
- **Delivery:** change speed, provenance, and tested recovery are what make a patch real.
- **Limits:** the examples assume a platform team. The invariant transfers; the internal tool names do not.

## Sources read

- https://google.github.io/building-secure-and-reliable-systems/
- https://github.com/google/building-secure-and-reliable-systems
- https://raw.githubusercontent.com/google/building-secure-and-reliable-systems/main/raw/toc.html
- https://landing.google.com/sre/static/pdf/SRS.pdf
