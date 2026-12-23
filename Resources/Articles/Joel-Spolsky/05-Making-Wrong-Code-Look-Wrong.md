---
title: Making Wrong Code Look Wrong
author: Joel Spolsky
url: https://www.joelonsoftware.com/2005/05/11/making-wrong-code-look-wrong/
year: 2005
category: Article — Joel Spolsky
focus: Put the fact that makes a line wrong onto the line
---

# Making Wrong Code Look Wrong — Joel Spolsky (11 May 2005)

The essay is a practitioner argument, not a study. The page is the 2005 article. A later site chrome records a revision date. This note uses the fetched essay. No team is measured, and no fault rate is reported.

## The claim

Robust code, in his telling, comes from conventions that make errors stand out on the screen, so a person reading or reviewing a line can see that it is wrong without a search through other files. He builds a ladder. Beginners cannot see clean from unclean. The next phase enforces superficial conventions such as brace style, which he mocks. Further skill notices legal code that is still a bad sign, such as a braceless one-line `if`. The level he wants to discuss is the fourth: invent the convention so that the sense of uncleanliness tracks a real error class.

The general rule is collocation. Making wrong code look wrong depends on getting the right things close together in one place on the screen. When he looks at a string he needs to know, there, whether it is safe. He does not want that fact in another file. Short functions, variables declared near their use, and a closing brace kept on the same screen are, for him, the same idea.

## The string example, and the two Hungarians

The worked example is a string that came from a user and must not be written into HTML until it is encoded. He does not develop an exploit. Encoding every such string at the moment of input hides the original from a later consumer that should not see HTML encoding. Encoding every string at the moment of output breaks markup the program itself built, such as a line-break tag. A prefix that travels with the value does better, in his telling. Unsafe user strings and strings known to be encoded are both strings. A naked write of the unsafe name, or an assignment of the request's result into a safe name, is wrong on that line if the convention holds. If every line is correct under the convention, he says the body is correct for that bug class. The next paragraph withdraws any claim of catching bugs on lines nobody reads.

He then splits Hungarian notation. Apps Hungarian, Charles Simonyi's practice in the Microsoft applications division, marks a kind the compiler will not keep apart: row versus column, a layout coordinate versus a window coordinate, a count of bytes versus an offset. Both can be integers. Assigning one to the other is the bug the prefix is supposed to make ugly. Systems Hungarian, which he says the Windows documentation writers produced by reading Simonyi's word "type" as a compiler type, restates the storage type (`l`, `dw`) and tells you almost nothing the language did not already know. The rebellion, including the .NET guidance not to use Hungarian, threw out both. The valuable remnant, for him, is the Apps idea, because it increases collocation. He says he has never seen the Word source. The function name he bets on is a wager, not a quotation. The history is insider narrative, not a citation study.

## Exceptions, and the limit

Exceptions get the same test. Two lines, a call and then a cleanup, look locally right. If the call can throw, the cleanup may not run. Knowing that it definitely runs requires the call tree. Checked exceptions make the search less painful and still do not put the fact on the line. His sentence is that exceptions eliminate collocation. He still wants them for a small script with one handler. He draws a line, as a stipulation, at code where a missed cleanup is intolerable. A reader can accept the prefix argument and reject the exception argument. A language with a distinct type for an unsafe string catches the bad assignment without a visual convention. He knows that possibility and still prefers a mark the eye sees without a trip. That preference is not measured against the compiler-enforced alternative.

## Why Mithril cites it

[The Law of Leaky Abstractions](04-The-Law-of-Leaky-Abstractions.md) is a different essay: hidden complexity still surfaces. This one is about a mark the eye can check. Brace style is the level he mocks. The convention he wants is one designed so that a real error class looks ugly. It is also a different secret from information hiding. Parnas wants a module's storage format invisible to its callers. Spolsky wants the kind of a value visible at every use. The essay does not discuss module boundaries. The code-quality skill asks for the kind in the name when the type will not separate it. A prefix scheme stays unencoded. The exception argument stays unencoded.

## Pairs with

- [The Law of Leaky Abstractions](04-The-Law-of-Leaky-Abstractions.md) — leaks. This essay points at that one when an overloaded operator hides what a line does.
- [Parnas 1972](../../Papers/01-On-the-Criteria-to-Be-Used-in-Decomposing-Systems-into-Modules.md) — a module hides a decision from its callers. This essay wants a kind of value visible at every use.
- [Bacchelli and Bird 2013](../../Papers/05-Expectations-Outcomes-and-Challenges-of-Modern-Code-Review.md) — understanding the change is the hard part of review. A local cue lowers that cost for one bug class. It does not answer their harder motives.
