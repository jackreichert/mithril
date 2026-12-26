---
title: On the role of scientific thought
author: Edsger W. Dijkstra
year: 1974
category: Paper
focus: Separation of concerns, and the split between correctness and desirability
---

# On the role of scientific thought — Dijkstra (EWD 447, 1974)

EWD 447, 30 August 1974. A short essay, not a design method. The citation `EWD-447` means this essay. It is not information hiding, and it is not a license to study one aspect by pretending the others do not exist. Listed for the complexity theme. Skill integration follows.

## What the essay argues

Intelligent thinking, as the essay describes it, studies one aspect of a subject in isolation for the sake of that aspect's own consistency, while knowing the other aspects are still there. The name Dijkstra gives that habit is the separation of concerns. He says it is not perfectly possible, and that it is still the only technique he knows for ordering one's thoughts. Focusing on one aspect does not mean denying the rest.

The separation he says is commonly neglected is the one between correctness and desirability. A program can be shown to meet its specification and still be the wrong thing to have built. If the specification is contradictory, no program meets it. If it is ambiguous, the question "correct program or silly bug?" has no answer, because nothing has fixed what the system is supposed to do. The specification is the interface between the people who will use the system and the people who will build it. Deciding what is wanted is a different job from building something that meets that decision.

A third confusion the essay names, inside computing departments, is the mix-up of a program with one execution of it, and of a language with one implementation of it. The LISP 1.5 manual is the example: the language description gives way to a sketch of a particular implementation.

## What this citation is not

Parnas 1972 hides a design decision inside a module so that other modules do not depend on it. This essay does not propose a module structure. Moseley and Marks use "separate" for accidental state and control that cannot be avoided. Their essay is explicit that this is not the same move as aspect-oriented separation of concerns. Do not cite `EWD-447` for either of those.

## Pairs with

- [Parnas 1972](01-On-the-Criteria-to-Be-Used-in-Decomposing-Systems-into-Modules.md) — a different cut: hide a decision, rather than study one aspect while remembering the others.
- [No Silver Bullet](04-No-Silver-Bullet.md) — essence as the conceptual construct, including specification.
- Theme [Complexity](../Themes/code-quality/complexity-and-deep-modules.md).
