---
title: Threat Modeling — Designing for Security
author: Adam Shostack
year: 2014
category: Security
focus: the four-question framework, STRIDE, data flow diagrams + trust boundaries, attack trees + libraries, mitigate/eliminate/transfer/accept
---

# Threat Modeling: Designing for Security — Adam Shostack (2014)

Local copy: none. This note is from public chapter guides, not a local book.

This is the 2014 book, not the later edition aimed at AI systems. Threat modeling is a repeatable way to answer four questions: What are we working on? What can go wrong? What are we going to do about it? Did we do a good job? The usual model is a diagram of how data moves, with trust boundaries drawn where the answer changes. A diagram nobody acts on is not the practice.

## Part I — Getting started

### Ch 1 — Dive In and Threat Model!

The way to learn is to model something small now. Draw how information moves, walk a structured list of threats against each element, and file what you find as work, not as a vibe. The four questions are the whole loop, and you can run them before you have read the theory. Students wait to feel qualified, or they produce a document whose success criterion is that it exists. The mix-up is between a skill you practice on a real system and a deliverable that satisfies a gate. The consequence of the gate is a diagram archived after the meeting. The consequence of one honest pass is a bug filed against a boundary you can still change. Simple models are allowed to be simple. A model that tries to be complete on the first afternoon does not get finished.

### Ch 2 — Strategies for Threat Modeling

People start from attackers ("what would a hacker do?"), from assets ("what are the crown jewels?"), or from the software you are actually building. The book argues for the software-centric default because you can draw it, you can see where it is wrong, and a missing flow is a visible gap. Attacker-centric sessions track the team's favorite villain. Asset-centric sessions stall on arguments about what is valuable. Diagrams, trust boundaries, and a structured brainstorm are the scaffolding, not the point. Students pick a lens implicitly and then cannot tell whether a quiet room means safety or a blind spot. The consequence of an unstated lens is a model that cannot be reviewed, because nobody knows what it was supposed to include.

## Part II — Finding threats

### Ch 3 — STRIDE

STRIDE is a mnemonic for the kinds of violation to ask about at each element: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege. Those line up with authentication, integrity, non-repudiation, confidentiality, availability, and authorization. Applied per element and per flow, it is a way to be systematic when memory and intuition favor the last incident. It is not a severity score and not a proof that you found everything. Students recite the six words and never point them at a specific process, store, or data flow, or they treat a filled STRIDE cell as a vulnerability already demonstrated. The mix-up is between a prompt and a finding. The consequence of the prompt with no element is a generic threat list that could describe any system, which will not change this one.

### Ch 4 — Attack Trees

An attack tree starts from an attacker goal and decomposes it into subgoals that combine with AND or split with OR. It is how you reason about one threat in depth and how you show someone else the paths, including the path that is several "unlikely" steps ANDed together. It is a poor primary way to discover threats you have not already named, because the goal at the root is a goal you thought of. Students use a tree instead of a systematic pass and miss the goals they did not put at the root. The mix-up is between exploring a known bad outcome and enumerating outcomes. The consequence of tree-only modeling is a beautiful decomposition of the attack you feared and no mention of the flow you forgot to draw.

### Ch 5 — Attack Libraries

A library such as a public attack catalog or a list your organization has accumulated makes the session repeatable and reminds you of attacks nobody in the room has personally seen. It is only as good as what it contains, and it anchors you to known patterns. Use it after a structured pass, or beside one, not as a replacement that you "finish" by checking every box that sounds familiar. Students either distrust lists because they are incomplete or trust them because they are long. The mix-up is between a prompt that jogged a new threat and a checklist that substituted for a model of this system. The consequence of the bare checklist is a review that passes any product the list was not written about, including yours.

### Ch 6 — Privacy Tools

A system can keep outsiders from reading a database and still harm people by collecting, combining, retaining, or using information in a way they did not expect and cannot undo. Privacy threat modeling asks about those flows. The chapter points at tools and frames used for that question, including Solove's taxonomy of privacy harms, contextual integrity, LINDDUN, and fair-information principles. Students bolt "privacy" on as a subset of information disclosure. Disclosure is one harm. Use and retention are others, and they exist when the access control works. The consequence of a security-only model is a product that is "secure" and still surprises a person with a use of their data the diagram would have shown if anyone had asked who the flow serves.

## Part III — Managing and addressing threats

### Ch 7 — Processing and Managing Threats

A workshop that ends with a long list has not finished. Threats need an owner, a priority, a bug or a decision, and a point at which you stop looking for this round. Tables and a risk ranking are how the list becomes work instead of a transcript. Different projects need different depth. A one-afternoon model of a small feature and a model of a new product are not the same artifact, and pretending they are is how teams either drown or skip. Students either track nothing, so the list dies in the notes, or they refuse to prioritize, so everything is critical and nothing is scheduled. The consequence of an ownerless threat is that it survives into the design by default, which is an acceptance you did not mean to make.

### Ch 8 — Defensive Tactics and Technologies

Each STRIDE class has families of defense. Authentication answers spoofing. Integrity controls answer tampering. Logging and evidence answer repudiation. Encryption and access control answer disclosure, and they are not substitutes for each other. Availability engineering answers denial of service. Authorization answers elevation of privilege. Defense in depth is several of these with different failure modes, not two copies of the same check. Students collect controls ("we use TLS") without tying a control to the threat it is there to kill. The mix-up is between a technology the stack includes and a mitigation of a specific element on the diagram. The consequence of the untied control is a architecture that looks defended and still has a flow no control covers. Name the element, the threat, and the control together, or the control is not yet a mitigation.

### Ch 9 — Trade-Offs When Addressing Threats

You can mitigate a threat, eliminate it by removing the feature or the data, transfer it, or accept it. Transfer includes insurance, a platform that contractually owns a layer, and, dangerously, the user. Acceptance is a decision with a named residual risk, not the silence after a meeting runs out of time. Cost, usability, and what remains if the control fails all belong in the choice. Students use "accepted" as a synonym for "we did not get to it," and they use "transferred" for a risk the other party has not actually agreed to carry. The consequence of a silent acceptance is that customers and operators inherit the exposure. The consequence of a fake transfer is that you find out who owns the risk during the incident.

### Ch 10 — Validating That Threats Are Addressed

The fourth question is whether you did a good job. That means the mitigation is in the design and in the code, a test or a review can see it, and the model still matches what was built. A new flow, a new component, or a moved trust boundary invalidates the comfortable feeling from the last meeting. Students treat the model as a historical document that was "done" at design time. The mix-up is between a model of the system you meant and a model of the system you shipped. The consequence of skipping validation is threat modeling as theater: diagrams that would have caught the bug, and a bug that shipped beside them anyway. Walk the diagram against the running system before you call the model current.

### Ch 11 — Threat Modeling Tools

Whiteboards, general drawing tools, and products built for threat models all reduce the friction of drawing and of tracking threats. None of them supply the judgment. A tool that emits a generic finding from a stencil will be believed past the point where the stencil matches the system. Pick a tool the team will actually open again. Students adopt a tool as the method, or they reject tools and then lose the model because it lived on a whiteboard that was erased. The mix-up is between a place the model lives and a machine that threats come out of. The consequence of the machine is a false sense that the library inside the tool has seen your system. It has seen the shapes you dropped on the page.

## Part IV — Technologies and tricky areas

### Ch 12 — Requirements Cookbook

A threat implies a requirement, and a requirement implies a control you can look for later. The cookbook is a set of security and privacy requirements you can start from, organized so prevention, detection, and response are all present, and so compliance language does not replace the actual threat. Requirements that cannot be validated recreate the theater problem. Students write "the system shall be secure" or paste a control catalog with no threat attached. The mix-up is between a requirement that names the outcome ("this action is attributable") and a requirement that names a product. The consequence of the untestable sentence is a review with nothing to fail. Traceability is how the fourth question gets an expected result. A usable requirement says who can do what, under which condition, and how you would notice the failure.

### Ch 13 — Web and Cloud Threats

A web system has a remote client you do not control, and a cloud system has a provider whose controls you rely on and cannot draw as if they were your process. Multi-tenant isolation, account boundaries, and the line between your responsibility and the platform's are the modeling problems. Students draw one box called "cloud" and another called "user" and then threat-model only the application process in the middle. The mix-up is between a dependency you operate and a dependency you must state an assumption about. The consequence of the missing assumption is a design that is secure if the neighbor tenant, the metadata service, or the client's environment behaves, and no one wrote down that bet. Write the assumption on the box you do not operate, then ask what happens when that assumption is false.

### Ch 14 — Accounts and Identity

Spoofing lives in the account lifecycle, not only on the login form. Enrollment, authentication, session handling, and recovery are all paths to the same privilege. Attackers pick the weakest step. A strong password check beside a recovery flow that trusts a guessable answer is a strong check on the path nobody will use. Students model "login" and leave "forgot password," support overrides, and account linking off the diagram. The consequence is a threat model of the ceremony and an incident in the side door. Recovery is part of authentication. If you would not accept the recovery factor as a primary login, you have already described the threat. Draw registration, recovery, refresh, and support impersonation as their own flows. Account linking is a second login, not a footnote.

### Ch 15 — Human Factors and Usability

People are components. They compare effort, they habituate to warnings, and they route around a control that blocks the job they were hired or asked to do. A security ceremony that is correct on paper and routinely bypassed is a failed mitigation. Model the human decisions, not a stick figure that always complies. Students write "user error" as the threat and training as the fix. The mix-up is between a person who failed a hostile design and a design that failed a person. The consequence of blaming the user is the same bypass, documented as a policy violation, until it is the incident. Usable security is a requirement on the control, not a separate nicety. If the secure path is slower than the bypass, the bypass is the design you shipped.

### Ch 16 — Threats to Cryptosystems

Cryptography fails in systems more often than it fails in the primitive: weak choice of primitive, bad randomness, keys that are guessable or widely copied, plaintext living beside the ciphertext, rotation and recovery nobody drilled. "Do not roll your own cipher" is the memorable rule and the smaller half. You still have to model the system around a good primitive. Students put a padlock icon on a flow and remove it from the threat list. The mix-up is between a mathematical object and the key management, the protocol, and the endpoints that use it. The consequence of the padlock is a design review that stops at the algorithm name while the key sits in the same store as the data.

## Part V — Taking it to the next level

### Ch 17 — Bringing Threat Modeling to Your Organization

Adoption fails when it depends on one enthusiastic person and a meeting nobody else has time for. Someone has to own the practice, it has to sit at a point in the lifecycle where the model can still change the design, and the team needs a way to tell that it is working other than "we had the meeting." Scale by making a small model ordinary, not by demanding a complete model of the company. Students launch a program with a template and a mandate. The mix-up is between compliance with the template and a model that changed a design this month. The consequence of the mandate without time and skill is checkbox diagrams. Training and review habits are part of the method because the method is social.

### Ch 18 — Experimental Approaches

STRIDE and data-flow diagrams are not the last word. Kill chains, alternative taxonomies, and research methods are worth knowing because a different decomposition surfaces different threats. A new method earns its place if it finds relevant threats the current method missed, communicates them to the people who must act, or costs less for the same findings. Novel vocabulary is not one of those improvements. Students replace a working practice with a more fashionable taxonomy because the old one feels basic. The mix-up is between a lens that changes what you see and a renaming of what you already see. The consequence of the rename is a reset of organizational skill with no gain in the bug list. Keep the four questions as the test of any new method: scope, threats, decisions, and a check that the decisions landed.

### Ch 19 — Architecting for Success

Threat modeling has to fit how engineering work actually moves, and its artifacts have to be usable by more than the person who drew them. A model that only a specialist can read will not be validated by the people who change the code. Failure modes of the practice itself are analysis paralysis, obsession with a perfect asset list, and a demand for completeness that prevents shipping a useful model. Students aim the practice at thoroughness and get a late, unread document. The mix-up is between a complete analysis and an analysis that arrived in time to change the system. The consequence of the late document is risk reduction on paper. The boundary object that matters is the one a designer, a developer, and a reviewer can argue about while the design is still cheap to change.

## Why it belongs in Mithril

- **Security:** the four questions are the design-time pass that a vulnerability checklist cannot replace.
- **Architecture:** trust boundaries are where validation and authorization have to be real.
- **Limits:** the 2014 technology chapters predate a lot of current infrastructure. The questions do not.

## Sources read

- https://www.wiley-vch.de/de/fachgebiete/computer-und-informatik/threat-modeling-978-1-118-80999-0
- https://www.ecampus.com/threat-modeling-designing-security-1st/bk/9781118809990
- https://shostack.org/books/threat-modeling-book
- https://shostack.org/threatmodeling
