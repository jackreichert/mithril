---
title: Memory safety (bounds, lifetimes, memory-safe languages)
category: Standards
focus: Spatial and temporal memory safety, memory-safe languages, C++ Core Guidelines, CISA roadmaps
---

# Memory safety — bounds, lifetimes, and the language

An agent-executable floor for a vulnerability class, not a language tutorial. Memory-unsafe code confuses two questions that a safe language answers by construction. Spatial safety: did this access stay inside the object? Temporal safety: was the object still alive? Type confusion is the sibling, in which the bits are read as the wrong kind of value. Use-after-free, out-of-bounds access, and double-free sit in this class. Listed for the security theme. Skill integration follows.

## The floor

1. **Prefer a memory-safe language for new code.** The class of bug is then the language's problem for the safe subset, instead of each reviewer's. A memory-safe language with an unsafe escape hatch does not make the unsafe block safe. The block is reviewed as unsafe code.
2. **When the code must stay in C or C++, adopt a rule set that forbids the dangerous subset.** The C++ Core Guidelines (editors Bjarne Stroustrup and Herb Sutter) are that rule set in this library, the way NASA's Power of 10 is the rule set for safety-critical C. Canonical: <https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines>. The profiles that matter here are type safety, bounds safety, and lifetime safety. Practical consequences: RAII for resources, a raw pointer that does not own, no explicit `new`/`delete` as the design, and a bounds-checked view (`span` or the equivalent) instead of pointer-plus-length arithmetic the caller hopes is right.
3. **Publish a roadmap for the unsafe code you already ship.** CISA, with the NSA, the FBI, and the cybersecurity authorities of Australia, Canada, the United Kingdom, and New Zealand, published *The Case for Memory Safe Roadmaps* on 6 December 2023. Canonical: <https://www.cisa.gov/resources-tools/resources/case-memory-safe-roadmaps>. The public guidance asks manufacturers to say when new code will be written in a memory-safe language and how the existing unsafe code, including dependencies, will be reduced. The announcement's claim, which this note relies on, is that on the order of two thirds of vulnerabilities in memory-unsafe languages are still memory-safety issues. Sanitizers (AddressSanitizer, UndefinedBehaviorSanitizer) detect. They do not remove the class.

## Review signals

| Signal in the change | Finding |
|----------------------|---------|
| New component in C or C++ with no stated reason it could not be memory-safe | Floor 1 |
| An `unsafe` block, FFI boundary, or allocator wrapper with no comment naming the invariant | Floor 1, the escape hatch |
| Owning raw pointer, manual `free`, `strcpy` / `sprintf` into a fixed buffer, or an index the type system does not bound | Floor 2 |
| Untrusted bytes parsed in a memory-unsafe language (a decoder, a file format, a network message) | Floor 2, highest priority |
| Sanitizers disabled for the code that needs them, or never run in CI | Detection gap, not a fix |

## Honest caveats

- This note does not teach Rust, and it does not rank memory-safe languages. Java, C#, Go, Swift, and Rust remove this class in different ways and each has an escape hatch. The floor is the class of bug, not the brand.
- Power of 10 and the Core Guidelines both shrink what the language will let you write. They are siblings, not duplicates. Power of 10 bans dynamic allocation in a flight-software setting. The Core Guidelines assume modern C++ and then constrain ownership and bounds. Use the one that matches the codebase.
- A rewrite of a working unsafe component into a safe language is a migration with its own defects. The roadmap can sequence it. A review should not demand a rewrite of unrelated code in the same change.
- Garbage collection closes use-after-free and does not close logic bugs, injection, or a bad trust boundary. Memory safety is one class. OWASP still applies.

## Related

- [NASA Power of 10](04-NASA-Power-of-10.md) — the safety-critical C sibling.
- [The Protection of Information in Computer Systems](../Papers/06-The-Protection-of-Information-in-Computer-Systems.md) — economy of mechanism. An unsafe language spends that budget on bounds the compiler will not keep.
- [OWASP Top 10](01-OWASP-Top-10.md) — memory safety is not one of the ten titles, and it is still how many native vulnerabilities arrive.
- Theme [Security](../Themes/other/security/security-review.md).
