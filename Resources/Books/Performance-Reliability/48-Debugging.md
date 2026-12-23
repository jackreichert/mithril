---
title: Debugging — The 9 Indispensable Rules for Finding Even the Most Elusive Software and Hardware Problems
author: David J. Agans
year: 2002
category: Performance-Reliability
focus: systematic debugging, reproduction, observation, one change at a time, audit trail
---

# Debugging — David J. Agans (2002)

A short method book. Agans's claim is that finding a bug is a discipline with nine rules, not a talent you either have or lack, and that the rules apply to software and hardware alike. Each rule gets a chapter of war stories whose point is when to apply it. The rules do not classify bug types, and they do not replace a memory model, a query plan, or a race theory. They stop the session from wandering. The public poster lists the nine rules. The book is the judgment around them. Listed for the operability theme. Skill integration follows.

## Per-chapter summary

### Ch 1 — Introduction

Debugging under pressure fails when the next action is whatever guess feels urgent. The book offers a sequence you can follow when you are stuck, and it treats software and hardware failures as the same kind of search. The introduction's job is to make the rest of the book a method rather than a collection of tips.

### Ch 2 — The Rules, Suitable for Framing

The nine rules are the index: understand the system, make it fail, quit thinking and look, divide and conquer, change one thing at a time, keep an audit trail, check the plug, get a fresh view, and if you didn't fix it, it ain't fixed. Seeing the set first matters because each later chapter is one rule in depth, and the rules correct each other. A fresh view does not excuse skipping the look.

### Ch 3 — Understand the System

Read how the system is supposed to work, and know what a correct result looks like, before changing it. A fix applied to a system you do not understand moves the symptom. The roadmap can be a design note, a trace of a healthy request, or the person who built the component. Guessing without that map is how a confident patch becomes a second bug.

### Ch 4 — Make It Fail

A bug you cannot reproduce is a story, not a case you can close. Make the failure reliable, then make the reproduction faster, so each experiment is cheap. When it only fails in the field, capture the conditions until you can cause it on purpose. Causing a failure in production is not the rule. Reproduce on a copy, or capture enough state to reproduce later.

### Ch 5 — Quit Thinking and Look

A theory is a hypothesis. The state of the system is the evidence. After you have an idea, inspect the actual value, the log line, the dump, or the trace, instead of reasoning for another hour. Thinking proposes the next look. It does not substitute for the look. This is the chapter that separates debugging from debating.

### Ch 6 — Divide and Conquer

Split the space that might contain the fault and ask which half still fails. Narrow the failing region before you explain the whole system. Binary search works on a call path, a data range, a config difference, or a sequence of commits. A theory about everything is what you build when you have not yet cut the problem in half.

### Ch 7 — Change One Thing at a Time

If two things change and the failure disappears, you do not know which change mattered, and you cannot put back the one that was innocent. One change, one observation, then the next change. A pile of simultaneous tweaks feels fast and throws away the result. The audit trail is what makes the single change reconstructable.

### Ch 8 — Keep an Audit Trail

Write down what you changed, what you expected, and what you saw, in order. Memory rewrites a long session, and a colleague cannot continue from a story you half remember. The trail is also how you notice that you have tried this already. A debugging session without a record is an experiment without a lab notebook.

### Ch 9 — Check the Plug

The assumption you did not test is the one that wastes the day: the wrong binary, the wrong environment, a disabled flag, a test that does not exercise the path, a cable, a clock. Start there when a sophisticated theory is not holding. The rule is not an insult. It is a cheap check placed before the expensive one.

### Ch 10 — Get a Fresh View

Explain the failure to someone who is not invested in your theory. The explanation often exposes the step you skipped, and a person who knows that subsystem will see the assumption you cannot see from inside it. Ego protects the first theory. The fresh view exists to break that protection without waiting for the failure to recur in front of a crowd.

### Ch 11 — If You Didn't Fix It, It Ain't Fixed

A bug that stopped appearing is not a fixed bug. You need a cause you actually changed and a failure you can no longer produce. Then check that the fix did not add a different failure. Closing the ticket because the symptom went quiet is how the same defect returns with a new reporter. This rule is the exit criterion for the other eight.

## Critiques worth knowing

- **A method, not a taxonomy.** The nine rules do not tell you that you have a lost update, an N+1, or a use-after-free. They tell you how to search. Bring the domain theory from elsewhere in this library, and use the rules to keep the search honest.
- **The stories are his.** The examples come from Agans's own systems, including hardware and embedded work. Transfer the rule. Do not wait for a story that matches your stack.
- **"Make it fail" has a safety bound.** Reproduction on a live system that can hurt people or corrupt the only copy of the data is not what the rule is for. Capture, then reproduce where a failure is affordable.
- **2002 has no distributed trace.** "Look" today includes the span, the structured log, and the profile. The rule still means look at those, rather than invent a cause that fits the dashboard from memory.

## Why it belongs in Mithril

- **Operability:** SRE's troubleshooting chapter says hypothesize and test. Agans is the fuller version of that discipline, including the exit rule that a vanished symptom is not a fix.
- **Pairs with Cook.** Agans is how you search one defect. Cook is why the search should not end by crowning a single root cause in a system that fails as a combination.
- **Listed, not yet a skill rule.** No skill yet encodes the nine rules as review checks. The summary is the source until one does.
