---
title: The Architecture of Complexity
author: Herbert A. Simon
year: 1962
category: Paper
focus: Nearly decomposable systems; hierarchy is not the same claim as information hiding
---

# The Architecture of Complexity — Herbert A. Simon (1962)

Proceedings of the American Philosophical Society, Vol. 106, No. 6 (12 December 1962), pp. 467–482. The citation `SIMON-62` means this essay's claim about near-decomposability. It does not mean a module hides a design decision. Listed for the complexity theme. Skill integration follows.

## The claim this library uses

A nearly decomposable system is one whose parts are approximately independent in the short run. In the longer run, the behavior of a part depends on the others only in an aggregate way. Short-run behavior inside a part can be studied as if the rest of the system were constant. Long-run behavior cannot. The essay's examples run from physics through biology and administration. The software use of the claim is the limit, not a design procedure the essay states.

## What not to collapse

Parnas's criterion is about which design decision a module hides, so that a likely change stays local. Simon's criterion is about the strength of interaction over two time scales. A decomposition can hide decisions and still be tightly coupled in the long run. "Modules do not interact" is not this essay, and it is not the 1972 paper either. The 1972 paper says hierarchical structure and a clean decomposition are desirable and independent.

## Pairs with

- [Parnas 1972](01-On-the-Criteria-to-Be-Used-in-Decomposing-Systems-into-Modules.md) — change-locality, not interaction strength.
- Theme [Complexity](../Themes/code-quality/complexity-and-deep-modules.md).
