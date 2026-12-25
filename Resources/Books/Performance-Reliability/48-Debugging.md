---
title: Debugging — The 9 Indispensable Rules for Finding Even the Most Elusive Software and Hardware Problems
author: David J. Agans
year: 2002
category: Performance-Reliability
focus: systematic debugging, reproduction, observation, one change at a time, audit trail
---

# Debugging — David J. Agans (2002)

Local copy: none. This note is from public chapter guides, not a local book.

Finding a bug is a search with rules, not a talent. The nine rules apply to software and hardware because both are systems that fail in a place you have not looked yet. They do not classify defect types. They stop the session from wandering. A public course built on the book (the FU Berlin debugging slides) names the sub-rules used below. The war stories are Agans's; the method is what transfers.

### Ch 1 — Introduction

Debugging under pressure fails when the next action is whatever guess feels urgent. The book offers a sequence you can follow when you are stuck, and it treats a software fault and a hardware fault as the same kind of search: the system was supposed to do something, it did something else, and the defect is a specific place in that gap. The introduction's job is to make the later chapters one method. Students open a debugging book looking for a taxonomy of bugs, or for a tool. The mix-up is between locating a defect and preventing, proving, or filtering defects, which the book explicitly is not. The consequence of starting without a method is a session that changes the system faster than it learns anything, and a fix that is only the last guess.

### Ch 2 — The Rules, Suitable for Framing

See the nine rules as a set before you practice one of them. Understand the system. Make it fail. Quit thinking and look. Divide and conquer. Change one thing at a time. Keep an audit trail. Check the plug. Get a fresh view. If you didn't fix it, it ain't fixed. They correct each other. A fresh view does not excuse skipping the look. A theory does not excuse skipping the plug. Students memorize the poster and then, in the incident, do the step that feels fastest. The mix-up is between knowing the names and using the set when a single rule would let you stay comfortable. The consequence of using only your favorite rule is a sophisticated search that never noticed the wrong binary.

### Ch 3 — Understand the System

Read how the system is supposed to work, and know what a correct result looks like, before you change it. That means the manual, read far enough to include the part you think you remember, the fundamentals, the mechanism on this path, and the tools you will use to look. The least understood part of a design is where the defects cluster, including defects you are about to add. A roadmap can be a design note, a trace of a healthy request, or the person who built the component. Students guess from the symptom because reading feels slower than patching. The consequence of a fix applied to a system you do not understand is a second bug, and a mental model that now includes the patch as if it were the design.

### Ch 4 — Make It Fail

A bug you cannot reproduce is a story, not a case you can close. Make the failure reliable, then make the reproduction faster, so each experiment is cheap. Start from a known state. Stimulate the real failure. Do not simulate it with a stub that assumes the cause you are trying to find. Intermittent bugs have an uncontrolled condition. Capture the signature until that condition is in the recipe. "That can't happen" means the model is wrong, not that the failure is unreal. Students reproduce by "running it until it works" and call the disappearance a fix. The consequence is a bug that returns on the customer's uncontrolled condition. Causing a failure in production, on the only copy of the data, is not the rule. Capture, then reproduce where failure is affordable.

### Ch 5 — Quit Thinking and Look

A theory is a hypothesis. The state of the system is the evidence. After you have an idea, inspect the value, the log, the dump, or the trace, including the details that are boring. Thinking proposes the next look. It does not substitute for the look. When the failure is intermittent, looking is how you catch it in the act rather than averaging it away. Students extend a plausible story for another hour because opening the debugger feels like not understanding. The mix-up is between reasoning, which is cheap and often wrong, and observation, which is slower and is the only thing that can end the argument. The consequence of another hour of thinking is a confident patch aimed at a cause the process never had.

### Ch 6 — Divide and Conquer

Split the space that might contain the fault and ask which half still fails. Narrow the region before you explain the whole system. The split can be a call path, a data range, a config difference, a sequence of commits, or a point you instrument so you know which side of a boundary the bad value is on. Start from the known-bad branch. Fix a known bug that is in the way, and remove noise that is not the failure, or the search space stays large on purpose. Students build a theory of the entire stack because they have not yet cut the problem in half. The consequence is a long explanation that cannot be tested, and a fix that touches the innocent half.

### Ch 7 — Change One Thing at a Time

If two things change and the failure disappears, you do not know which change mattered, and you cannot put back the one that was innocent. One change, one observation, then the next change. That includes the "obvious" second tweak you are sure is harmless. A pile of simultaneous edits feels fast and throws away the result. The audit trail is what makes the single change reconstructable when you are tired. Students batch fixes because each one is small. The mix-up is between a small diff and a single hypothesis. The consequence of the batch is a green run you cannot explain, followed by a revert that reintroduces the bug because you reverted the wrong line. If you already batched them, revert to the last known state and reapply one at a time.

### Ch 8 — Keep an Audit Trail

Write down what you changed, what you expected, and what you saw, in order. Memory rewrites a long session, especially the step that failed. A colleague cannot continue from a story you half remember, and you cannot notice that you have already tried this. The trail is a lab notebook, not a status report for management. Students keep the trail in their head because stopping to write feels like not debugging. The mix-up is between time spent typing and time spent repeating an experiment you forgot. The consequence of no record is a night that ends with "we changed a lot of things and it seems better," which is not a result the next person can trust. The note can be rough. It cannot be reconstructed tomorrow from memory.

### Ch 9 — Check the Plug

The assumption you did not question is the one that wastes the day: the wrong binary, the wrong environment, a disabled flag, a test that does not exercise the path, a cable, a clock, a build that did not actually install. Check it when a sophisticated theory is not holding, and check it earlier than your pride prefers. The rule is not an insult. It is a cheap observation placed before the expensive one. Students skip it because they are sure the environment is the one they think it is. Certainty about the setup is itself a hypothesis. The consequence of the unchecked plug is a deep investigation of a failure that is not the failure in front of you.

### Ch 10 — Get a Fresh View

Explain the failure to someone who is not invested in your theory. The explanation often exposes the step you skipped, which is why a rubber duck works before the other person speaks. A person who knows that subsystem will see the assumption you cannot see from inside it. Ask for the view before you have spent a day defending the first theory. Ego protects that theory. The fresh view exists to break the protection without waiting for the failure to recur in front of a crowd. Students treat asking as a confession that they are not senior enough. The consequence is a senior engineer stuck for a day on a premise a colleague would have rejected in five minutes. Ask before the theory has hardened, not after you have defended it in writing.

### Ch 11 — If You Didn't Fix It, It Ain't Fixed

A bug that stopped appearing is not a fixed bug. You need a cause you actually changed and a failure you can no longer produce under the recipe from "make it fail." Then check that the fix did not add a different failure. If the only evidence is that the symptom went quiet, you may have changed the uncontrolled condition by accident. Closing the ticket on silence is how the same defect returns with a new reporter. This rule is the exit criterion for the other eight. Students confuse "we cannot reproduce it anymore" with "we removed the defect." The consequence is a regression that was never absent, only unobserved, and a postmortem that cannot say what the fix was.

### Ch 12 — All the Rules in One Story

The rules are a set used together, not a menu. One investigation needs the map of the system, a reliable failure, a look at the real state, a split of the search, a single change, a written trail, a check of the obvious setup, another person's eyes, and a proof that the fix is what stopped the failure. A story that uses all of them is the antidote to treating each chapter as optional color. Students pick the three rules that match their temperament and call the rest personality. The consequence of the partial set is a hole exactly where their temperament does not look: the careful thinker who never reproduces, or the experimentalist who never asks whether the plug was in.

### Ch 13 — Easy Exercises for the Reader

The method is a practice. Exercises put a described failure in front of you and ask which rule you violated by the action you want to take next. The point of an exercise is to notice the urge to guess, to change two things, or to explain the whole system, and to replace that urge with the next legal step. Students read the rules, agree, and do not drill them, so the first use is a real outage. The mix-up is between recognizing a rule in a summary and applying it when the description is messy. The consequence of no practice is that pressure selects the old habit. The exercises are the book's attempt to make the habit move before the outage does.

### Ch 14 — The View from the Help Desk

The same rules apply when you are not the person at the failing machine. You still need them to make it fail, which means the questions you ask have to produce a recipe, not a mood. "It doesn't work" is not a signature. What were they doing, what did they expect, what appeared, what changed, can they do it again. You still check the plug, because the customer's environment is the assumption you cannot see. Students either believe the report as a complete defect description or dismiss it because the user is "confused." The consequence of the first is a search for the wrong failure. The consequence of the second is a real failure that never gets a recipe. Stay on the call until they can make it fail once, on purpose, while you watch.

### Ch 15 — The Bottom Line

The rules are obvious, which is why people abandon them when they are tired, senior, or scared. The book exists to make the obvious sequence the thing you do after the first guess fails, and preferably before. Debugging is a search with an exit condition. It is not a performance of insight. Students finish a method book feeling that they already knew it. They did. The mix-up is between knowing and doing it on the next bug, when the shortcut looks faster. The consequence of the shortcut is the same long session the rules were written to prevent, followed by a fix that is only the absence of the symptom. Put the poster where you will see it after the first guess fails, and then follow it.

## Why it belongs in Mithril

- **Operability:** a vanished symptom is not a fix, and a guess is not a look.
- **Limits:** the rules do not identify a lost update or a use-after-free. They keep the search honest while another book supplies the mechanism.
- **Safety:** "make it fail" means a reproduction you can afford, not a production experiment on the only copy of the data.

## Sources read

- https://www.amazon.com/Debugging-Indispensable-Software-Hardware-Problems/dp/0814474578
- http://oasis.unisa.ac.za/search~S1?/i9780814471685/i9780814471685/1,1,1,E/frameset&FF=i9780814471685&1,1,
- http://www.inf.fu-berlin.de/inst/ag-se/teaching/K-DEBUG-2007/11_intro-rules-1-2-3.pdf
- http://www.inf.fu-berlin.de/inst/ag-se/teaching/K-DEBUG-2007/13_rules-8-9.pdf
- https://embeddedartistry.com/blog/2017/09/06/debugging-9-indispensable-rules/
