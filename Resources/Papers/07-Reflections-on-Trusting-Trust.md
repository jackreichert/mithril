---
title: Reflections on Trusting Trust
author: Ken Thompson
year: 1984
category: Paper
focus: A compiler trojan that survives in the binary after the malicious source is removed
---

# Reflections on Trusting Trust — Ken Thompson (1984)

Turing Award lecture, Communications of the ACM, vol. 27, no. 8, pp. 761–763, August 1984. DOI 10.1145/358198.358210. Thompson's point is that you cannot decide a binary is clean by reading the source that claims to have produced it, if the compiler that produced it was already compromised. The paper is a demonstration of that limit. It is not a how-to, and this summary does not add the missing steps. Listed for the security and delivery themes. Skill integration follows.

## The demonstration, in stages

A program can be written so that its output is its own source. That is the first stage, and it only shows that a program can carry a description of itself.

A compiler can be taught to recognize a particular source, such as a login program, and to emit an extra behavior that the source does not contain. Anyone reading the login source sees a clean program. The binary does something else. That is the second stage, and it already means source review of the login program is not a review of the binary.

The same compiler can be taught to recognize its own source. When it compiles a compiler, it emits both the login behavior and the logic that recognizes the compiler. After that version is built, the malicious source is removed. The clean compiler source, compiled by the infected binary, produces another infected binary. Reading the compiler source you have now does not show the trojan. Rebuilding "from clean source" with that binary preserves it. That is the third stage.

## What it means for a review

A clean diff is not a clean build. The thing that runs is the output of a toolchain: compiler, assembler, package installer, CI image, and whatever those fetched. Trusting the repository and not the toolchain is the mistake the lecture names.

The practical consequence, which the supply-chain note already approaches from the other side, is to pin and isolate the build, to prefer reproducible builds, and to treat an unpinned CI action as code you did not review. Thompson's lecture is why those controls exist. It does not, by itself, say which pin format to use.

The famous moral of the lecture is that you cannot trust code you did not totally create yourself. Taken flatly, that is a counsel of despair, because nobody creates the whole stack. Read it as a boundary on what source review can prove. It cannot prove the binary.

## Limits

The lecture is three pages and a thought experiment grounded in a real compiler. It is not a catalog of modern supply-chain attacks, and it does not evaluate reproducible-build projects that came later. Those are how a team shrinks the trusted set. They do not repeal the observation that some binary remains at the bottom of the chain.

## Pairs with

- [Software supply chain security](../Standards/08-Supply-Chain-Security.md) — provenance, pinned builds, signed artifacts.
- [OWASP Top 10](../Standards/01-OWASP-Top-10.md) A08 — integrity failures, including the build.
- Theme [Security](../Themes/other/security/security-review.md) and Theme [Delivery](../Themes/systems-design/delivery.md).
