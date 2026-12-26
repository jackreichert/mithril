---
title: Site Reliability Engineering: How Google Runs Production Systems
author: Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy (eds.)
year: 2016
category: Performance-Reliability
focus: SLIs/SLOs, error budgets, toil, monitoring, incident response, release engineering
---

# Site Reliability Engineering — Beyer, Jones, Petoff, Murphy (eds.) (2016)

Paraphrased from the official 2016 HTML edition. This is not the 2026 second edition, and it is not a third-party PDF.

SRE is what you get when software engineers are accountable for production and are not allowed to spend all their time there. The book is an operations discipline: pick a reliability target, measure it, spend the gap on change, and treat the rest of the work as engineering.

## Part I — Introduction

### Ch 1 — Introduction

Systems do not run themselves, and hiring more operators as the system grows does not scale. Google's answer is to staff operations with people who write software, and to cap the operational share of their time so the rest goes to engineering that removes the next year's work. The team owns availability, latency, performance, efficiency, change, monitoring, emergency response, and capacity. The numerical trick is the error budget: 100% reliability is the wrong target for almost everything, because the last nines cost more than users can notice and they forbid change. Most outages follow a change, so rollouts have to be progressive and reversible. Students meet SRE as a job title or a toolchain. It is a bargain between velocity and an explicit reliability target. The consequence of skipping the bargain is either a freeze on change or a service that fails more often than anyone agreed to.

### Ch 2 — The Production Environment at Google, from the Viewpoint of an SRE

Later chapters assume a warehouse-scale computer, not a pet server you can log into. Hardware is fungible. A cluster manager places jobs. Storage, networking, a lock service, and monitoring are shared services with their own failure modes. Above that sits the service software, built and reviewed in one development environment, talking RPC. A sample request is the map: it is named, scheduled, balanced, and served by a job that does not care which machine it landed on. Students memorize product names and miss the constraint. If your debugging plan starts with a shell on "the" server, you are not in this environment, and you are also not in most current clouds. The consequence of ignoring the substrate is to copy a practice, such as a global lock service or a custom scheduler, that only makes sense when you already have one.

## Part II — Principles

### Ch 3 — Embracing Risk

Past a point, another nine of reliability costs wildly more and makes the service worse for users, because features and fixes stop shipping. Risk is a dial, not a moral failure. The useful measure is user-visible unavailability, not a machine's uptime, and the target is the level at which users are still happy enough that further reliability is a bad trade. SRE's job is to hit that level on purpose, including by refusing work that buys reliability nobody can use. Students hear "embrace risk" as permission to be sloppy, or hear reliability as a duty to maximize. Both miss the cost curve. The consequence of an unnamed target is an argument after every outage about whether the team failed, when the missing artifact was a number everyone had accepted in advance.

### Ch 4 — Service Level Objectives

An indicator is a measurement users would recognize: success rate, latency, freshness, correctness. An objective is a target on one indicator over a window. An agreement is a business contract with a penalty, and most internal targets are not agreements no matter what the dashboard calls them. Pick a few indicators, aggregate them so a single user journey is visible, and set the target from user pain rather than from what the system happened to do last quarter. The error budget is the allowed shortfall. While it remains, risky change is acceptable. When it is gone, reliability work comes first. Students collect dozens of charts and call each one an SLA. The consequence is a negotiation with no arithmetic, and a target so tight or so loose that it never changes a launch decision.

### Ch 5 — Eliminating Toil

Toil is not "work I dislike." It is manual, repetitive, automatable, tactical, and devoid of enduring value, and it grows with the service. A little of it feels productive. That is the trap. The organization aims to keep operational work under half of each person's time so the rest can be engineering: novel judgment that leaves a permanent improvement. If a human has to touch the system during normal operations, that touch is a bug in the system. Students automate a script once and leave the surrounding clicks as "just ops," or they call any unpleasant design work toil and refuse it. The consequence of an uncapped toil load is a team that is too busy to remove the reason it is busy, until the only available project is hiring.

### Ch 6 — Monitoring Distributed Systems

Monitoring exists to notice what a human must do now, to debug afterward, and to see long-term trends. A page is for a symptom that threatens users and has a response. Causes belong in diagnostics. The four golden signals are latency, traffic, errors, and saturation. Latency needs a tail, not only a mean, because the mean hides the requests users actually hate. Black-box checks tell you the service is failing from the outside. White-box checks tell you why, and they tempt you to page on every internal wiggle. A team that alerts on causes learns to ignore the pager, which is the Bigtable lesson in the chapter. Students add a dashboard and call the system monitored. The consequence is either silence until users complain, or a pager that trains its owner to sleep through the one alert that mattered.

### Ch 7 — The Evolution of Automation at Google

Automation is a force multiplier only when it is consistent, fast to act, and a platform other work can extend. Saving keystrokes is the weakest reason, and the one people cite first. The stronger reasons are identical repairs, lower time to repair, and action that does not wait for a person. The cluster-turnup story is the maturity ladder: expert shell scripts, then detection of drift, then idempotent convergence owned by service teams, then a scheduler that makes the external glue unnecessary. Specialized one-off automation becomes the next snowflake. Students stop at the script that encoded one expert's habits. The consequence is a faster way to apply a unique mess, and a mean time to repair that still depends on the person who wrote the script.

### Ch 8 — Release Engineering

Releasing is an engineering function, not the last manual step of development. The philosophy is self-service, high velocity, hermetic builds that do not depend on a laptop's hidden state, and policy enforced by the toolchain rather than by a person's memory. Continuous build, a branching model you can explain, tests, packaging, and deployment are one pipeline. Configuration is data in that pipeline, not a file someone edited on a server. Start this when the service is small. Students treat release engineering as the person who runs the deploy, or as a freeze calendar. The consequence of a non-hermetic, hand-driven release is that you cannot rebuild the binary that is failing, and you cannot ship the fix without repeating the accident.

### Ch 9 — Simplicity

Stability and agility fight when every change has to understand accidental complexity. Boring technology fails in ways you have already practiced. Code is a liability, so deleting it is a feature, and a minimal API is smaller than the set of calls someone might someday want. Modularity only helps if a change stays inside one module. Releases should be simple enough that doing them often is cheaper than batching them into a risky event. Students defend complexity as job security or as flexibility. Flexibility you do not have a requirement for is another failure mode. The consequence of a system nobody can hold in their head is an outage during an "obvious" change, followed by a rule that nobody may change it.

## Part III — Practices

### Ch 10 — Practical Alerting from Time-Series Data

The monitoring chapter said what to page on. This chapter says how a time-series system becomes that page. Applications export variables. A collector stores them as labeled series. Rules are expressions over those series, and an alert fires only after the condition has been true long enough to reject flap. The monitoring system itself has to be sharded or it becomes the outage. White-box rules know the internals. Black-box checks do not, and you want both. Separate the rule from the target list so one rule covers many jobs. The specific system in the chapter is historical. Students copy its architecture as a product requirement, or they page on a raw gauge with no duration and no symptom. The consequence is a monitoring outage during the production outage, or a rule that fires on noise until someone deletes it.

### Ch 11 — Being On-Call

On-call is a shift with a quantity and a quality, not a personality type. Quantity means a human number of pages and a rotation that leaves people able to do project work. Quality means the pages are actionable and rare enough that each one is a real event. Compensation does not fix a bad rotation. People need to feel safe taking action, including risky mitigation, or they will sit on a growing incident. Overload is the obvious failure. Underload is the quiet one: a rotation that never pages produces an on-call who cannot act when it finally does. Students staff on-call as heroism or as a punishment. The consequence of an unbalanced rotation is either burnout or a first page that is also the first time that person has touched production.

### Ch 12 — Effective Troubleshooting

Troubleshooting is a loop, not a gift. Start from the report, triage what is actually broken, examine the system, diagnose with a hypothesis, test and treat, and keep the result even when it is negative. A negative result rules out a branch. Guessing without a look, or changing several things before the next observation, throws the result away. Systems can be built to make this easier, with logs and metrics that answer the next question instead of dumping state. Students jump to the cause of the last incident that looked similar. The consequence is a confident fix applied to the wrong layer, and a second incident created by the treatment. The cure is not declared until the failure mode you named is actually gone.

### Ch 13 — Emergency Response

When the system is already broken, the response is part of the system. The chapter walks emergencies caused by a test, by a change, and by a process, and asks what the response did as carefully as what the trigger did. A test that can take production down is an emergency you scheduled. A change-induced failure wants a rollback more than a new theory. A process failure is often the absence of a step people assumed someone else owned. Afterward, keep a history, ask the improbable "what if," and test the thing you are afraid of on purpose. Students treat the emergency as a pause in engineering. The consequence of not writing down what worked is that the next similar page starts from zero, including the ones you caused yourself.

### Ch 14 — Managing Incidents

An unmanaged incident has a recognizable shape: everyone stares at the technical puzzle, communication is accidental, and people freelance into the same host. A managed incident separates responsibilities, keeps a command post, maintains a live state document, and hands off that document rather than a vibe. Declare the incident early enough that the structure exists before the confusion peaks. The technical work still happens. It stops being the only channel. Students think incident management is bureaucracy that slows the person who could fix it. The consequence of freelancing is two mitigations that undo each other, and a status story that does not match the system. The consequence of declaring too late is that the structure arrives after the damage has already split the team.

### Ch 15 — Postmortem Culture: Learning from Failure

A postmortem is a written learning artifact for a significant failure, and it is blameless on purpose. Blame is not politeness. It is an epistemic failure: people hide the actions you most need to hear. The writeup has to be shared or it is a diary, and the action items have to be tracked or it is a ritual. Introducing the culture means rewarding the writeup and refusing to use it as a performance weapon, including when the author is senior. Students write a postmortem to find the person, or they write one that lists causes and never changes a system. The consequence of blame is the next outage arriving with no accurate timeline. The consequence of unowned actions is a growing library of the same incident.

### Ch 16 — Tracking Outages

You cannot manage a class of failure you cannot count. Alert routing and an outage tracker turn a storm of pages into one incident with a start, an end, tags, and a place to attach the writeup. Aggregation matters because five alerts for one user-visible failure are not five outages, and a reliability target computed from raw alerts is fiction. Tagging is what makes later analysis possible: trigger, cause, detection. The side effect of a shared log is a better handoff and a memory the team would otherwise rewrite. Students use the pager history as the reliability report. The consequence is a debate about whether the quarter was bad, conducted without a list of incidents anyone agrees happened, and an error budget computed from noise.

### Ch 17 — Testing for Reliability

Unit and integration tests do not tell you whether the production system fails the way you think. Add production-shaped tests: disaster drills, probes that continuously hit the live path, canaries, and tests of the tools you would use during the outage. The build environment has to make those tests ordinary, and they have to be fast enough that people run them. A test that is expected never to fail teaches you nothing when production is the first time the path runs. Configuration and the push process are part of the surface under test. Students stop at a green unit suite and call the service tested. The consequence is a confidence number that describes the laptop, not the fleet, and a recovery tool that breaks on first use.

### Ch 18 — Software Engineering in SRE

If SRE only operates, toil grows until the team is an ops team with a new name. Software engineering inside SRE means products that remove classes of operational work, staffed and given time on purpose. The capacity-planning case contrasts a traditional imperative plan, full of hand-built steps, with an intent-based one: state the capacity you need and let a solver produce the layout. Building the tool is the easy part beside getting other teams to adopt it and protecting the developers from being pulled back into the pager. Students hear "SRE writes code" and staff a team with no project time. The consequence is a permanent prototype, and a capacity process that remains a spreadsheet whose author is on vacation during the launch.

### Ch 19 — Load Balancing at the Frontend

One larger machine does not absorb a global request stream. Physics, failure, and blast radius still require many machines, so the first problem is choosing which place receives the user. DNS is the first load balancer: the answer a client gets can steer it, with all the caching and stickiness that implies. A virtual IP then hides which specific frontend owns the address. Students think load balancing starts at a reverse proxy inside one region, and they treat DNS as a phone book rather than a control loop. The consequence of a naive DNS or VIP design is traffic that cannot move when a site is sick, or traffic that moves so stickily that a recovery never fills. Frontend balance is a different problem from how tasks inside one site share the work.

### Ch 20 — Load Balancing in the Datacenter

Once a request is inside the site, it still has to reach a healthy task. A bad task should stop receiving work. Flow control is the simple version. A lame-duck state is the robust one: the task finishes or sheds in-flight work and is drained before it disappears, so deploys do not cut users off. Clients cannot keep a connection to every backend, so they use a subset, random or deterministic, and then a policy. Round robin assumes equal cost. Real queries, machines, and noisy neighbors violate that, which is why least-loaded and weighted policies exist. Students pick an algorithm from a blog and apply it at both layers. The consequence of no lame duck and no subsetting is deploy-time errors and a mesh of connections that falls over when you add backends.

### Ch 21 — Handling Overload

Queries per second is a poor measure of load, because queries are not equal. A limit expressed in QPS protects the wrong thing and rejects the wrong users. Per-customer limits stop one tenant from eating the service. Client-side throttling pushes back before the server is a pile of retries. Criticality lets you shed low-value work first. Utilization, not only the request rate, is the signal. When you do refuse, the error has to be recognizable so clients do not retry as if the request were lost. Connections themselves are load. Students add retries and call it reliability. The consequence is a retry storm that turns a brownout into an outage, aimed first at the customers you least wanted to drop.

### Ch 22 — Addressing Cascading Failures

A cascade is overload that creates more overload. Queues grow, latency rises, callers time out and retry, health checks kill the tasks that were merely slow, and the remaining tasks take a larger share. Prevention is bounded queues, deadlines that actually cancel work, load shedding, and a degraded mode you have tested. Recovery can restart the cascade if a cold cache or a slow start makes the fresh tasks look dead. Triggers include process death, updates, rollouts, ordinary growth, and drains that concentrate load. The immediate moves are to add capacity only if it will live, stop the health-check spiral, drop or degrade traffic, and cut batch load. Students scale out and restart. The consequence is a larger fleet dying in the same pattern, faster.

### Ch 23 — Managing Critical State: Distributed Consensus for Reliability

Some state must have one answer even when processes and networks fail: who is leader, what the config is, whether the lock is held. Split brain, human failover, and homegrown membership are how teams fake that answer and then serve two of them. Distributed consensus, in protocols that have been proved and implemented carefully, is the tool. The architecture patterns are a replicated state machine, a configuration store, leader election, a lock service, and a queue that must not lose or double-commit. Performance comes from a stable leader, batching, leases for reads, and attention to disk and latency, not from fewer replicas than safety allows. Students treat a database row or a ZooKeeper-shaped library they have not configured as "basically Paxos." The consequence of an unproven membership scheme is two writers, which is worse than an outage.

### Ch 24 — Distributed Periodic Scheduling with Cron

A single-machine crontab dies with the machine, and a naive distributed cron double-fires or skips when leadership moves. At fleet scale the scheduler has to remember which run was started, which means the cron state itself is critical state and wants a consensus group. Jobs must be idempotent, because "exactly once" is a claim about the work, not a flag on the launcher. The leader launches. Followers exist so a crash does not forget a launch or repeat it blindly. Students run cron on one host and call it highly available, or they assume the scheduler's at-least-once delivery is safe for a payment job. The consequence is a missed batch that nobody notices, or a second run that charges, emails, or deletes again.

### Ch 25 — Data Processing Pipelines

A periodic pipeline looks simple until the work is uneven, the schedule slips, and a dozen jobs start together. Monitoring that only says the last job exited zero hides stale output. Thundering herds and moiré patterns appear when many periodic jobs align on the clock and hit the same downstream. Distributed execution makes the "one machine ran the script" mental model false. A workflow system treats the pipeline as a controller over stages, with an explicit correctness claim and a plan for continuity when a stage is late. Students equate a successful batch exit with fresh, complete data. The consequence is a report or a model that quietly serves yesterday, or a load spike that arrives because the clocks agreed.

### Ch 26 — Data Integrity: What You Read Is What You Wrote

Users define integrity as "I can read what I wrote," not as "a backup job exists." Replication copies corruption and deletion as faithfully as it copies good data. An archive and a backup answer different ages of failure. Defense in depth stacks soft deletion, backups whose restore has been practiced, replication for availability, and out-of-band detection that notices a runaway delete the replicas all agree on. The objective is a recovery system. A backup you have not restored is a hypothesis. The case studies are losses that were recovered because detection and a real restore path existed, not because a snapshot policy was written down. Students say "we have three replicas" and stop. The consequence is a durable copy of the mistake, discovered when the only good version has aged out.

### Ch 27 — Reliable Product Launches at Scale

A launch is a planned surge of change and traffic, and it fails in predictable places: dependencies nobody listed, capacity assumed from a laptop test, clients that retry, a rollout with no reverse. A launch checklist forces those questions while there is still time, covering architecture, integration, capacity, failure modes, client behavior, automation, and the rollout plan. Useful techniques are staged rollouts, feature flags, explicit handling of abusive clients, and a load test that resembles the launch. A coordination role helps a large organization converge. The checklist does not launch the product, and it rots if it is a form nobody updates. Students treat the launch as a date on a calendar. The consequence is a first hour in which the new feature and the old dependency fail together, with no flag to turn.

## Part IV — Management

### Ch 28 — Accelerating SREs to On-Call and Beyond

A new on-call who is handed the pager and a wiki is being trained by the next incident. A structured path is cumulative: how the service is built, then how it fails, then how to change it. Project work should teach the system, not fill a queue of chores. The skills are reverse engineering a system you did not build, comparing evidence instead of defending a hunch, and improvising when the runbook ends. Concrete practices are reading postmortems, role-playing the disaster, breaking and fixing something real, writing the doc you wished you had, and shadowing the rotation early. Students use "trial by fire" as a selection filter. The consequence is a long time-to-useful, and a first solo page that is also the first time the person has seen the failure mode.

### Ch 29 — Dealing with Interrupts

A person cannot hold a design in their head and also answer a random production question every few minutes. Flow is a real constraint, so interrupt handling is a design problem, not a personal toughness problem. The team has to decide which work may interrupt which people, and then make the interrupt self-contained: the ticket says what to do, not "prod looks weird." Polarizing time, so some hours or some people take the stream while others finish engineering work, beats pretending everyone can multitask. Then reduce the interrupts at the source or the rotation is permanent. Students split every engineer across project and tickets and call it balance. The consequence is unfinished project work and interrupts handled by whoever context-switches worst.

### Ch 30 — Embedding an SRE to Recover from Operational Overload

When a team is drowning, adding a person to the same pager shares the drowning. Embedding an SRE is a recovery project with phases. First, learn the service and name the real sources of stress, including the small flammable issues that turn every page into a novel. Second, write that down in a form the team believes, including an honest postmortem, and sort the fires by type. Third, change the system: basics first, help clear the kindling, explain the reasoning, and ask questions that leave the team owning the result. Students send a hero to "stabilize prod" by working harder. The consequence is a quiet month and the same overload the week the hero leaves, because no source of toil was removed.

### Ch 31 — Communication and Collaboration in SRE

Production meetings are a control loop: a short agenda, the people who can act, and decisions about risk rather than a tour of everyone's week. Inside SRE, teams work better with mixed skills and explicit techniques for disagreement than with a room of identical specialists. Collaboration across SRE, and between SRE and a product team, fails when the structure of the project does not match the communication the change requires. The chapter's cases are a cross-SRE effort and a large migration undertaken with a product organization. Students add meetings until the calendar is the coordination mechanism. The consequence is status without decisions, and a migration that surprises the people who will be paged for it. A tight production meeting exists to change a risk, not to perform awareness.

### Ch 32 — The Evolving SRE Engagement Model

SRE cannot deeply engage every service, and a review performed the week before launch is the most expensive time to discover that the service cannot be operated. A production readiness review walks engagement, analysis, improvements, training, onboarding, and then continuous improvement. Earlier engagement costs less than a late veto. The longer evolution is to stop reviewing bespoke snowflakes and instead offer frameworks and a platform so a new service is born with the operational properties the review used to demand. Some services get a lighter form of support on purpose. Students treat the review as a gate whose job is to say no. The consequence is either SRE as a bottleneck on every launch, or a stack of exceptions that never become a platform.

## Part V — Conclusions

### Ch 33 — Lessons Learned from Other Industries

Aviation, medicine, the military, and similar fields already run systems where failure kills. The transferable lessons are not their org charts. They prepare, they drill, they keep spare capacity, they certify people for the role, they gather requirements before they design, and they use defense in depth. They also write down failures, automate repetitive operations, and make decisions with a structure instead of with the loudest person in the room. Students quote these industries as an argument for more process in general. The process that matters is the one that has been practiced against a realistic failure. The consequence of borrowing the vocabulary without the drills is a safety culture that exists in the slide deck and disappears on the first real page.

### Ch 34 — Conclusion

The close, written from a career that started in an operations group before the name SRE existed, treats the book as a record of an engineering discipline rather than a catalog of internal tools. The practices in the earlier chapters are the point: an explicit reliability target, a budget that makes velocity and safety the same conversation, toil treated as a defect, and failure examined without blame. Students finish an anthology by adopting the tool names. Those names are period details of one company's stack. The consequence of copying the proper nouns without the bargain in the introduction is a rebranded operations team that still cannot say what reliability it is selling or what it will stop shipping to protect it.

## Why it belongs in Mithril

- **Delivery:** SLOs, error budgets, and release engineering turn reliability into a launch decision.
- **Operability:** golden signals, actionable pages, and blameless writeups are the floor for on-call.
- **Limits:** Borg-scale mechanisms do not transfer. The target, the budget, and the postmortem do.

## Sources read

- https://sre.google/sre-book/table-of-contents/
- https://sre.google/sre-book/introduction/
- https://sre.google/sre-book/production-environment/
- https://sre.google/sre-book/embracing-risk/
- https://sre.google/sre-book/service-level-objectives/
- https://sre.google/sre-book/eliminating-toil/
- https://sre.google/sre-book/monitoring-distributed-systems/
- https://sre.google/sre-book/automation-at-google/
- https://sre.google/sre-book/release-engineering/
- https://sre.google/sre-book/simplicity/
- https://sre.google/sre-book/practical-alerting/
- https://sre.google/sre-book/being-on-call/
- https://sre.google/sre-book/effective-troubleshooting/
- https://sre.google/sre-book/emergency-response/
- https://sre.google/sre-book/managing-incidents/
- https://sre.google/sre-book/postmortem-culture/
- https://sre.google/sre-book/tracking-outages/
- https://sre.google/sre-book/testing-reliability/
- https://sre.google/sre-book/software-engineering-in-sre/
- https://sre.google/sre-book/load-balancing-frontend/
- https://sre.google/sre-book/load-balancing-datacenter/
- https://sre.google/sre-book/handling-overload/
- https://sre.google/sre-book/addressing-cascading-failures/
- https://sre.google/sre-book/managing-critical-state/
- https://sre.google/sre-book/distributed-periodic-scheduling/
- https://sre.google/sre-book/data-processing-pipelines/
- https://sre.google/sre-book/data-integrity/
- https://sre.google/sre-book/reliable-product-launches/
- https://sre.google/sre-book/accelerating-sre-on-call/
- https://sre.google/sre-book/dealing-with-interrupts/
- https://sre.google/sre-book/operational-overload/
- https://sre.google/sre-book/communication-and-collaboration/
- https://sre.google/sre-book/evolving-sre-engagement-model/
- https://sre.google/sre-book/lessons-learned/
- https://sre.google/sre-book/conclusion/
