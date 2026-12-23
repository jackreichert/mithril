---
title: "Modern Code Review: A Case Study at Google"
author: Caitlin Sadowski, Emma Söderberg, Luke Church, Michal Sipko, and Alberto Bacchelli
url: https://sback.it/publications/icse2018seip.pdf
year: 2018 (ICSE-SEIP)
category: Paper
focus: At Google, review was introduced for understandability, and the logged process is small and often one reviewer
---

# Modern Code Review: A Case Study at Google — Sadowski et al. (ICSE-SEIP 2018)

ICSE-SEIP 2018, Gothenburg, 27 May–3 June 2018. DOI: 10.1145/3183519.3183525. This note is the authors' version. The PDF says the definitive version of record is the ACM publication at that DOI. Sadowski, Söderberg, Church, and Sipko are listed at Google. Bacchelli is listed at the University of Zurich.

The study uses 12 interviews, a survey of 44 authors who had recently sent a change, and Critique logs. The abstract's log set is about 9 million reviewed changes. The scale they state is more than 25,000 developers and more than 20,000 source changes each workday. Modern code review, in their introduction, is informal, tool-based, asynchronous, and focused on reviewing code changes. The fourth clause is their addition to the three-part definition in [Bacchelli and Bird 2013](05-Expectations-Outcomes-and-Challenges-of-Modern-Code-Review.md).

## Why review exists there

An early employee, interviewed for the history, says that although it is great if reviewers find bugs, the foremost reason for introducing review was to force developers to write code other developers could understand, because code has to teach future developers. The move marked a shift from a research codebase optimized for prototyping to a production codebase. Review was also supposed to make more than one person familiar with each piece of code. Later expectations include consistency of style and design, adequate tests, and the security property that no single developer can commit arbitrary code without oversight.

Coding the interviews yields four themes: education, maintaining norms, gatekeeping, and accident prevention. Which theme dominates depends on the relationship between author and reviewer. They say these expectations can map onto the Microsoft ones, and that the focus they heard is education plus readability, which does not line up with a picture of review as group problem solving. Defect finding is welcomed and is not the only focus. Review history is also used after approval, to see how a change evolved.

## Ownership, readability, and the logs

The codebase is a tree. Each directory has owners. Anyone may propose a change anywhere. An owner of that directory or a parent must approve before commit. Owners are expected to have their own code reviewed too.

Readability is a language certification, introduced to keep style and norms consistent. A developer sends changes to readability reviewers and, once those reviewers are confident, receives the certification. Every change must be authored or reviewed by someone with certification for the languages used. Reviewer suggestion computes a smallest set that meets ownership and readability. Usually one reviewer satisfies both.

On the logs they report: over 80% of changes involve at most one iteration of resolving comments. Median time to first feedback is under an hour for small changes and about five hours for very large ones. The median latency of the whole review process, across all sizes, is under 4 hours. Over 35% of changes modify one file, and about 90% modify fewer than ten. Over 10% modify a single line. The median number of lines modified is 24. Fewer than 25% of changes have more than one reviewer. The median reviewer count is 1. They contrast those figures with larger and slower industrial medians they cite, including about 15 to 24 hours to approval elsewhere. The comparison numbers are citations, not a re-computation.

## What still breaks, and what the survey can bear

Breakdowns from the interviews are mostly social. Distance is geographic or organizational. Tone and power show up in comments, including dragging out a review or withholding approval. On the subject of the review, teams disagree about design: some want most of the design complete before the first review, and others want to discuss design in the review. Missing context for why the change exists produces the wrong expectations. The tool complaint they highlight is customization of how many approvals are required.

All 44 survey respondents agreed that code review at Google is valuable (14 agree, 30 strongly agree). An internal Critique satisfaction figure they report is 97%. On one particular change, "the review was a good use of my time" is mixed: 2 strongly disagree, 4 disagree, 14 neutral, 11 agree, 13 strongly agree. The least satisfied replies were very small changes or changes that existed only to trigger some other process. Only 2 of the 44 said the comments had found a bug. That is a count of replies, not a defect rate for the 9 million changes.

Reviewer time, from instrumented sessions in five weeks of October 2016, averages 3.2 hours a week (median 2.6). That is reviewer time across many changes. The four-hour figure is end-to-end latency of one change. They are not the same quantity. Comments per change fall as authors' tenure grows. They postulate that the educational effect may pay off over time. The postulate is not a measured learning gain.

## Why Mithril cites it

Bacchelli and Bird, at Microsoft, found that finding defects is the main reason people say they review, and that understanding the change is the bottleneck. This paper is one company whose origin story puts understandability first, with ownership and readability as the gates that let one reviewer be policy rather than a rubber stamp. The public Google pages still tell a reviewer to start with design and to keep a change near a couple of hundred lines. This paper does not audit reviewers against those pages. Its own design-breakdown theme is the tension worth keeping: some teams do not want design argued inside the review. The review skill encodes that guard: if the contract settled design outside the diff, a blocking design finding needs the diff to contradict the contract. The logged median of 24 lines is an observation about one codebase. It is not a replacement for the public size guidance. Ownership, readability, and that median stay unencoded.

## Pairs with

- [Bacchelli and Bird 2013](05-Expectations-Outcomes-and-Challenges-of-Modern-Code-Review.md) — expectations and outcomes at Microsoft. Cited in this paper as the earlier study.
- [What to look for in a code review](../Articles/Google-Engineering/02-What-to-Look-For-in-a-Code-Review.md) — the public rubric. Design first, and do not accept a degradation of code health.
- [The CL Author's Guide](../Articles/Google-Engineering/03-The-CL-Authors-Guide.md) — the public size guidance this paper's median does not rewrite.
