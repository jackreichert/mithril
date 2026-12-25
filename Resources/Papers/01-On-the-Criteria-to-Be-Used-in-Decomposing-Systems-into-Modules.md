---
title: On the Criteria to Be Used in Decomposing Systems into Modules
author: David L. Parnas
year: 1972
journal: Communications of the ACM, Vol. 15, No. 12
category: Paper
focus: Information hiding, interface/implementation split
---

# On the Criteria to Be Used in Decomposing Systems into Modules — D. L. Parnas (1972)

The paper that introduced **information hiding** as the criterion for modular decomposition. ~6 pages. The conceptual root of nearly every modern software-design idea.

## The thesis

Two ways to decompose a system into modules:
1. **Decompose by step** — each module does one stage of the work (parse, then process, then output).
2. **Decompose by design decision** — each module hides one decision; its interface is what other modules need to know to use it; its implementation can change without ripple.

Parnas argues the *second* is dramatically better because:
- **Changes are localized** — change one decision, change one module.
- **Modules can be developed independently** — interface is the contract.
- **Comprehension is easier** — readers don't need to understand internals.

## The KWIC example

Parnas uses a "Key Word In Context" indexing system. He shows two designs:
- **Modularization 1** (by step): main loop reads → circular shifts → alphabetizes → outputs.
- **Modularization 2** (by hidden decision): each module hides a representation choice (line storage, shifter representation, alphabetizer representation, output format).

The changes he walks through are the input format, whether every line is kept in core, packing four characters to a word, storing an index of the shifts rather than storing the shifted lines, and alphabetizing once versus searching or partial alphabetizing as in Hoare's FIND. The input format stays confined in both decompositions. Indexing language and output paging are not the paper's examples.

## Why this paper underpins modern practice

- **Encapsulation** in OO languages.
- **Interface vs implementation** in every API.
- **Information hiding** is the rationale, not "good practice for its own sake."
- **Deep modules** is Ousterhout's vocabulary in *A Philosophy of Software Design*. It is a later operational reading of information hiding. It is not a sentence of this paper, and citing "APOSD restates Parnas" as if the 2018 terms were his is a mis-citation.
- **DDIA's storage chapter**: the choice of LSM-tree vs B-tree is a Parnas-style hidden decision.

## What's most quoted
> "We propose instead that one begins with a list of difficult design decisions or design decisions which are likely to change. Each module is then designed to hide such a decision from the others."

## How it differs from "modularization for its own sake"
Parnas's argument is *predictive*: design for changes that *will* happen. Lines-of-code modularity is irrelevant; *change-locality* modularity is everything.

## Two further sentences in the same 1972 paper

The criterion above is not the only result. The abstract says the second decomposition, implemented on the conventional assumption that a module is one or more subroutines, will be less efficient. The conclusion says an efficient implementation abandons that assumption: a subroutine or a program may be assembled from code that belongs to several modules. The same conclusion says a hierarchical structure and a clean decomposition are both desirable and independent of each other. Both sentences are in this paper. They do not wait for a later Parnas essay.

[Simon 1962](11-The-Architecture-of-Complexity.md) is a different claim. Near-decomposability is short-run approximate independence and long-run aggregate dependence. "Modules do not interact" is neither Simon nor this paper.

## Pairs with
- [Out of the Tar Pit](03-Out-of-the-Tar-Pit.md) — state and control, plus required accidental complexity.
- [EWD 447](10-On-the-Role-of-Scientific-Thought.md) — study one aspect while knowing the others exist. Not information hiding.
- [Simon 1962](11-The-Architecture-of-Complexity.md) — interaction strength over two time scales.
- **A Philosophy of Software Design** (Ousterhout) — deep modules, in his vocabulary.
- *Clean Architecture* — Uncle Bob's restatement at the architecture scale.
- [Garlan and Shaw 1994](15-An-Introduction-to-Software-Architecture.md) — KWIC again, with connector styles added to the two decompositions.
