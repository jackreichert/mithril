---
title: Team Topologies — Organizing Business and Technology Teams for Fast Flow
authors: Matthew Skelton, Manuel Pais
year: 2019
category: Engineering Culture & Process
focus: Four team types, three interaction modes, Inverse Conway Maneuver, cognitive load
---

# Team Topologies — Skelton & Pais (2019)

Local copy: none. This note is from public chapter guides, not a local book.

The 2019 book, not a later edition, is a small vocabulary for team shape and team interaction so that change can flow. Conway's law is the mechanism. Cognitive load is the limit. The patterns name what is already happening more often than they predict a metric.

### Ch 1 — The Problem with Org Charts

An org chart records who reports to whom. The system records who must talk to whom to ship a change. Those diagrams diverge, and the second one wins. Teams treated as pools of interchangeable people, moved by project, do not develop a stable communication structure, so the software cannot develop a stable one either. Cognitive load shows up as bottlenecks: a team that owns more than it can understand becomes a queue. Students try to fix flow by redrawing the reporting lines or by adding a process on top of the same team boundaries. The consequence is a reorg that leaves the deployment dependencies untouched, and a chart that looks accountable while every change still waits on the same three groups.

### Ch 2 — Conway's Law and Why It Matters

Conway's observation is that a design mirrors the communication structure that produced it. That is a force, not a joke and not only a warning. If you want a system with a certain shape, you shape the teams so that the communication you need is the communication that is cheap. The reverse, or inverse, Conway maneuver is that deliberate shaping. Architectures that let a team ship without a cross-team meeting are the ones that survive. Students treat Conway as an excuse after a bad split, or they "fix" the architecture in a document the teams are not arranged to implement. The consequence of ignoring the force is a microservice diagram owned by a single shared database and a single shared release train.

### Ch 3 — Team-First Thinking

The team is the unit that delivers, not the individual and not the project staffing sheet. Small, long-lived teams keep trust and context that a new group cannot reconstruct each quarter. A team has an API of its own: what it owns, how you ask it for something, and what it will not take on. Cognitive load is the budget. Intrinsic load is the domain itself. Extraneous load is accidental friction from tools and unclear ownership. Germane load is the useful learning. Students cut load by adding people to the same team, which adds communication, or they split the team without splitting the system. The consequence is a group that is permanently at capacity and still ships through heroics. Add a boundary before you add a person, or the new person joins the same overload.

### Ch 4 — Static Team Topologies

Before the four fundamental types, most organizations already sit in a static topology they did not choose: a functional handoff from development to operations, a single huge team, or a copy of a DevOps picture that does not match their constraints. Anti-patterns are stable too. They just stabilize the wrong flow. The DevOps topology catalog is a menu of arrangements people have already tried, including ones that only work at a certain size. Students adopt a picture from a conference because it is modern. The consequence is a topology that matched someone else's pain and adds a new handoff to yours. Choose a static shape for the constraint you have now, and expect to outgrow it. Name the pain the picture was invented for before you copy the picture.

### Ch 5 — The Four Fundamental Team Topologies

Stream-aligned teams are the default: one team, one valuable stream of work, end to end. Enabling teams help a stream-aligned team learn a capability, then leave. Complicated-subsystem teams own a part that genuinely needs specialist depth most teams should not hold. Platform teams offer an internal product, small enough to be useful and stable enough to consume as a service. Most teams should be stream-aligned. The other three exist to keep those teams from drowning. Students rename every existing group to one of the four without changing what it owns, or they build a platform that is a ticket queue. The consequence of a platform that cannot be consumed without a meeting is a fifth team type: a bottleneck with a new name.

### Ch 6 — Choose Team-First Boundaries

Software boundaries should be drawn so that one team can hold them. Fracture planes are the places a split is honest: business domain, regulatory regime, change cadence, risk, user persona, technology when it truly cannot be shared, and location when collaboration across it is fiction. A split that follows an old layering (UI team, database team) often cuts every change. Students draw boundaries from a technical preference and then staff a team across the resulting dependency. The consequence is a "service" that cannot ship unless three teams are free the same week. The test of a boundary is whether the team on one side can change it without holding a design meeting on the other. If every change still needs a joint design meeting, the fracture was not real.

### Ch 7 — Team Interaction Modes

A pair of teams needs an explicit interaction, and it should change. Collaboration is two teams working together for a while to discover something. It is expensive and it is how you learn. X-as-a-service is a thin, stable consumption of another team's offering, which is what a platform is for once the interface is real. Facilitating is an enabling team helping a stream-aligned team become able to proceed alone. Students leave every relationship in permanent collaboration, which feels supportive and consumes two teams to do one team's work, or they jump to a service interface before either side knows the contract. The consequence of a mode that cannot end is a standing meeting where a boundary should be. Write down when the current mode should end, or it will not end.

### Ch 8 — Evolve Team Structures with Organizational Sensing

A topology is a hypothesis. Sensing is how you notice it is wrong: a stream-aligned team that always needs the same collaborator, a platform that still requires a project to use, an enabling engagement that has lasted a year. Those signals say to split, to absorb, to turn a collaboration into a service, or to send an enabling team somewhere else. Students treat the four types as a target operating model to install once. The consequence of a frozen topology is that the org chart becomes the new legacy system, and the software starts to mirror the outdated communication again. Evolution is the practice. The types are the vocabulary you use to describe the next change. A standing exception is a signal, not a footnote on the target model.

### Ch 9 — Conclusion

The closing argument is an operating model whose unit is the team, whose constraint is cognitive load, and whose design work never finishes. Flow of change is the outcome you are buying. Reporting lines, tool choices, and architecture diagrams are inputs only insofar as they make a stream-aligned team able to ship with the interaction modes it can afford. Students leave with a poster of four boxes. The consequence of the poster without sensing is a rename of the existing departments. The useful test, a year later, is whether a typical change crosses fewer teams than it did, and whether the teams it does cross can say which mode they are in and when that mode should stop. Count the teams a typical change crosses. That count is the result that matters.

## Why it belongs in Mithril

- **Architecture:** a service boundary that three teams must cross is a team-design defect, not only a code defect.
- **Flow:** interaction modes make "temporary" collaboration expirable.
- **Limits:** the four types are a vocabulary. They do not predict delivery performance by themselves.

## Sources read

- https://www.fishpond.co.uk/Books/Team-Topologies-Skelton-Matthew-Pais-Manuel/9781942788812
- http://webseitz.fluxent.com/wiki/TeamTopologies
- http://www.syndetics.com/index.php?isbn=1942788819/toc.html
