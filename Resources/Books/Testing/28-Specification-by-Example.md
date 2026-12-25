---
title: Specification by Example
author: Gojko Adzic
year: 2011
category: Testing
focus: Executable specifications, collaborative requirements, living documentation, BDD/ATDD
---

# Specification by Example — Gojko Adzic (2011)

Local copy: none. This note is from public chapter guides, not a local book.

The book collects process patterns from teams that were building the right software, not only building software quickly. One artifact, a key example, is asked to do three jobs: state the requirement, run as a check, and document the behavior that is actually true. The patterns are the practice. The case studies are the same patterns under different constraints.

## Part 1 — Getting started

### Ch 1 — Key Benefits

The problem is not only defects. It is rework caused by building a plausible reading of a vague request, then discovering the other reading after the code exists. Teams that illustrate requirements with examples before they build report faster change, higher product quality, less rework, and better alignment between the people who want the change and the people who ship it. Students hear those benefits as a claim that a tool will raise velocity. The benefits show up when the examples are the requirement, not an extra document beside it. The mix-up is between testing the code you wrote and agreeing the behavior before the code makes the disagreement expensive. The consequence of skipping the agreement is a correct implementation of the wrong rule, which a unit suite will happily lock in.

### Ch 2 — Key Process Patterns

The patterns are a pipeline, and the chapter walks one change through them so the later chapters have a shape. Start from a business goal and derive scope, instead of accepting a feature list as fate. Specify collaboratively. Illustrate with examples. Refine those examples down to the ones that define the rule. Automate the check without rewriting the specification into code. Validate often enough that a lie cannot linger. Let the validated examples become the documentation system. Students adopt step four, the examples, and skip the goal and the refinement. An unrefined pile of examples is not a specification. The consequence is a suite that is long, brittle, and still ambiguous about which rule it meant. The rest of the book is each pattern in enough detail to fail at it in a specific way.

### Ch 3 — Living Documentation

Authoritative documentation is documentation that cannot disagree with the system, because a disagreement fails the build. Ordinary tests can be that documentation when they were written to be read as specifications. A documentation-centric model starts from that readable artifact and treats the automation as a way to keep it true, rather than starting from a test harness and hoping a human summary stays current. Students keep a wiki for "the real requirements" and a suite for "the tests," then act surprised when they diverge. The mix-up is between a document about the system and a document the system is checked against. The consequence of the wiki is that the page people trust is the stale one, which is worse than having no page.

### Ch 4 — Initiating the Changes

How you start depends on what is already true. A greenfield project can take the patterns on as part of a wider process change and aim them at quality from the first stories. An existing project often starts by automating functional checks so there is a net under change. If testers already own automation, introduce a tool that keeps the specification readable rather than replacing the testers with a framework. If developers already trust test-driven development, use that discipline as a step up to examples that include the business, not as a substitute for them. Culture changes by doing the workshop, not by announcing the name. Students roll out a tool and call it the process. The consequence is Gherkin that nobody in the business reads, which has the cost of the practice and none of the alignment.

## Part 2 — Key process patterns

### Ch 5 — Deriving Scope from Goals

A requirement list is often a solution pretending to be a goal. Ask why the change exists, who it is for, where the value comes from, and what outputs those people expect to see. Scope is the smallest set of examples that would achieve that, and the people who will build it should be allowed to propose a cheaper "I want" when they understand the why. Students treat a handed-down feature as the scope, then illustrate it faithfully. Faithful illustration of the wrong scope is an expensive way to be compliant. The mix-up is between understanding the request and understanding the goal the request was an attempt to meet. The consequence of the feature list is a system that matches the ticket and misses the reason the ticket was opened.

### Ch 6 — Specifying Collaboratively

A specification written alone encodes one person's assumptions, including the ones they do not know they made. Business, development, and testing in one workshop — the trio people later called the three amigos — surface the edge the author would have left implicit. The workshop is a conversation that produces examples, not a meeting that reviews a document already finished. Students send a representative who will "gather requirements" and write them up afterward. That recreates the wall. The mix-up is between presence and a later summary of presence. The consequence of the summary is that the disagreement happens in the pull request, or in production, instead of in the hour where changing the rule was still cheap. Invite the people who will implement, test, and live with the rule, and stop when the examples no longer disagree.

### Ch 7 — Illustrating Using Examples

Abstract language ("handle invalid input gracefully") fits several behaviors, and each reader picks one. A concrete example forces the choice: this card, this date, this decline, this reason. Examples are how you illustrate, not how you decorate a paragraph that remains the real specification. Students add one happy-path example under a vague sentence and think the sentence still governs. If the example and the sentence can disagree, you have two specifications. The mix-up is between an example that defines the rule and an example that merely demonstrates a sentence. The consequence of the sentence staying in charge is that the suite passes and a second reader implements a different gracefulness. Write the boundary on each side of the rule, and the case the team actually argued about, before you write the happy path.

### Ch 8 — Refining the Specification

Raw workshop notes are not a specification. Refine them to key examples: the smallest set that captures the rule and its boundaries, each precise enough to test, with incidental detail removed. A value that does not change the outcome is noise. A scenario that scripts clicks is hiding the rule inside the current UI. One example should be about one concept. Students keep every combination the workshop mentioned, or they parameterize fields that never affect the result. The mix-up is between coverage of the rule and coverage of the input space. Exhaustive combinations belong to other tests. The consequence of the unrefined suite is a reader who cannot see which cell matters, and a check that breaks when a label changes.

### Ch 9 — Automating Validation without Changing Specifications

Make the examples executable with a thin glue layer. The specification text stays in the domain language a non-programmer can read. The glue binds that text to the system. The moment the specification gains selectors, database rows, or assertions about internal structure, you have changed the specification into a test script. Students "just put the automation in the scenario" because it is one file and therefore simple. It is one file with two jobs, and the technical job wins. The mix-up is between a readable decision and the code that checks it. The consequence is a suite only the automator can edit, which means the business has left the conversation the earlier chapters existed to create. Selectors, fixtures, and drivers belong in a layer the scenario does not mention.

### Ch 10 — Validating Frequently

An example that does not run is a document, and documents drift. Run the executable specifications against the real system as part of the build, often enough that a failure is news about a recent change. Frequency is what makes the documentation living. A nightly suite that is red by morning, and ignored, is not validation. Students treat the suite as a regression pack to run before a release, which is late enough for a wrong rule to have spread into more code. The mix-up is between having automated checks and trusting them this week. The consequence of a stale red suite is that people stop believing the examples, and the specification loses the only property that made it better than a wiki.

### Ch 11 — Evolving a Documentation System

A pile of true examples is not yet a documentation system. Someone has to be able to find the rule that governs a question, trust that the page is current, and change it when the rule changes. That means structure, names in the domain language, and a habit of deleting examples that no longer earn their place. Listen to the documentation: if people cannot use it to answer a question, it is not done. Students archive every scenario forever because deleting a test feels unsafe. The mix-up is between a history of decisions and a description of the system as it is. The consequence of the archive is that the living document becomes a junk drawer, and readers go back to asking a person, which is the problem the system was meant to retire.

## Part 3 — Case studies

### Ch 12 — uSwitch

uSwitch, a busy UK price-comparison site, is the chapter's evidence that the patterns are not reserved for a greenfield team that already calls itself agile. The public framing of the case is a legacy environment, separate development and testing, complicated partner integrations, and a multi-year change in how software was delivered. The lesson to be able to explain is the sequence, not a slogan: they had to change the process they had, not install an ideal one, and the interesting result is a team that can move an idea to production without giving up the quality that used to require a slow handoff. Students read a case study as a company to imitate feature for feature. The consequence of imitation is a copied tool chain on top of an unchanged handoff. The transferable object is that a separated, legacy organization can still make examples the place where quality is discussed.

### Ch 13 — RainStor

RainStor is the small, specialized product in the set. The chapter's job is to show the patterns where the domain is technical enough that "just talk to the business" is not a simple meeting. A student should be able to explain why key examples still matter when most of the audience is engineers: the examples are how the people who build, test, and accept the product stop using private definitions of the same rule. Students skip this kind of case because it is not a web checkout. The mix-up is between a business stakeholder in the colloquial sense and the person who is allowed to say the rule is wrong. The consequence of examples that only the automator understands is a technical product with the same hidden disagreements as a non-technical one, buried under vocabulary that sounds precise.

### Ch 14 — Iowa Student Loan

Iowa Student Loan is the regulated, legacy organization in the set. Rules about money, eligibility, and compliance do not forgive a workshop that "captures the idea" and leaves the boundary case for later. The chapter is there so a student can explain how the patterns look when change is constrained by an existing system and by obligations that are not the team's to relax. Students treat specification by example as a startup practice and waterfall-shaped institutions as out of scope. The mix-up is between a heavy process and a precise example. A regulated domain needs the precise example more, because an ambiguous "gracefully" becomes an audit finding. The consequence of keeping the rules in prose policy documents is a suite that checks the software and a policy no build can catch when the software drifts.

### Ch 15 — Sabre Airline Solutions

Sabre Airline Solutions is the large, multi-team case. The hard problem at that scale is not discovering that examples are useful. It is getting many groups to specify in a way that another group can read, and keeping the practice from fragmenting into local dialects. A student should be able to explain why a workshop that works for one squad does not automatically become an organizational capability. Students copy a single team's scenario style and declare the company adopted the book. The mix-up is between a team practice and a shared language across teams that integrate. The consequence of the local dialect is living documentation that is alive only inside one group, while the boundary between groups is still a vague interface contract.

### Ch 16 — ePlan Services

ePlan Services sits in a domain of plans, eligibility, and exceptions, the kind of rule set that looks small in a requirements sentence and large in examples. The chapter's teaching point is refinement: incidental detail will swamp a benefits rule unless the key examples are aggressive about what they omit, and collaboration matters because the exception often lives in one person's head. Students either under-specify ("the system shall apply the plan rules") or paste the entire rate table into every scenario. The mix-up is between an example that pins a boundary and a dump of the database. The consequence of the dump is a specification nobody will read, which sends the team back to the sentence that was ambiguous in the first place.

### Ch 17 — Songkick

Songkick is the consumer web product in the set, where the temptation is to specify the interface: click this, see that. The patterns still want the business behavior — what a fan is owed when an event changes — written so a redesign of the page does not invalidate the rule. A student should be able to explain why a passing UI script can be a failed specification. Students equate executable specification with browser automation because that is the tool they already have. The mix-up is between a check that drives the current screens and an example that would still make sense if the screens were replaced. The consequence of the script is a suite that breaks on a layout change and never stated the rule the layout was supposed to serve.

### Ch 18 — Concluding Thoughts

The cases do not add a new pattern. They show that the same failures recur: starting with a tool, writing the examples after the code so they describe whatever was built, leaving incidental detail in, automating in the specification text, and not running the result. The concluding move is to start with the next real change, in the workshop, with one goal and a few key examples, rather than with a program to convert the whole backlog. Students wait until the process is designed. The mix-up is between adopting a name and specifying one piece of work this way. The consequence of the program is a month of framework choice and a backlog that is still ambiguous. The consequence of one honest workshop is a team that has felt the disagreement while it was still cheap.

## Why it belongs in Mithril

- **Testing:** an acceptance example is a requirement that can fail the build, not a script of the current UI.
- **Specification:** key examples omit what does not change the outcome.
- **Limits:** the case studies are illustrations of constraints, not templates to copy.

## Sources read

- https://livebook.manning.com/book/specification-by-example/table-of-contents
- https://www.simonandschuster.com/books/Specification-by-Example/Gojko-Adzic/9781617290084
- https://livebook.manning.com/book/specification-by-example/chapter-12/ch12
