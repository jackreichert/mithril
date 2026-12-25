# Standards Citations

Index of standards cited by the framework. For per-page URLs of the open-licensed standards (every individual 12-Factor page, every OWASP Top 10 entry, etc.) see [`../README.md`](../README.md).

## Open-licensed (linked, not mirrored)

| Standard | License | Canonical URL |
|----------|---------|---------------|
| OWASP Top 10 (2021) | CC BY-SA 4.0 | <https://owasp.org/Top10/2021/> |
| OWASP ASVS v4.0.3 | CC BY-SA 4.0 | <https://github.com/OWASP/ASVS> |
| The Twelve-Factor App | CC BY-SA 3.0 | <https://12factor.net> |
| Google Style Guides | CC BY 3.0 | <https://google.github.io/styleguide/> |
| Airbnb JavaScript Style Guide | MIT | <https://github.com/airbnb/javascript> |
| PEP 8 | Public domain (PSF/CC0-equivalent) | <https://peps.python.org/pep-0008/> |

## Not mirrored (copyright restrictions)

| Standard | Holder / License | URL |
|----------|------------------|-----|
| NASA's Power of 10 Rules | © Holzmann / NASA-JPL; freely reproduced widely but originally in IEEE Computer (Jun 2006) | <https://web.eecs.umich.edu/~imarkov/10rules.pdf> (commonly hosted course PDF) |

The Power of 10 paper is short and the *rules themselves* are stated in many derivatives (NASA tech reports, JPL coding standards). Treat the IEEE Computer publication as the canonical citation; most online PDFs are course copies, which are gray-area redistribution.

## Public guidance cited by the 2026-12 notes

These are linked, not mirrored. Confirm the current text at the canonical URL before treating a version as final. None of these rows is legal advice.

| Document | What this library uses it for | Canonical URL |
|----------|--------------------------------|---------------|
| NIST Privacy Framework 1.0 (January 2020) | Map behind the privacy floor (Identify-P, Govern-P, Control-P, Communicate-P, Protect-P) | <https://www.nist.gov/privacy-framework> |
| GDPR, Regulation (EU) 2016/679, Article 5 | Purpose limitation, data minimisation, storage limitation, named as principles. Scope is a legal question | <https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679> |
| C++ Core Guidelines (Stroustrup & Sutter, eds.) | Type, bounds, and lifetime profiles when code stays in C++ | <https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines> |
| CISA, *The Case for Memory Safe Roadmaps* (6 December 2023), with NSA, FBI, and the cybersecurity authorities of Australia, Canada, the United Kingdom, and New Zealand | Why new code prefers a memory-safe language, and why a roadmap should say how existing unsafe code will shrink | <https://www.cisa.gov/resources-tools/resources/case-memory-safe-roadmaps> |
| SPDX License List | Identifiers for the license field on an SBOM (`MIT`, `Apache-2.0`, `GPL-3.0-only`, and the rest of the list) | <https://spdx.org/licenses/> |

## Versioning notes

- **OWASP Top 10**: 2021 is current; 2017 still cited in some tooling. Refresh ~every 4 years.
- **OWASP ASVS**: v4.0.3 mirrored. v5 was in late draft as of 2025; check the GitHub repo for current.
- **PEP 8**: living document — refresh occasionally.
- **Airbnb JS Style Guide**: living, but slow-moving since the original maintainers transitioned the repo.
- **Google Style Guides**: per-language, updated independently.
