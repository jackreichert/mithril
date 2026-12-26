---
title: Privacy floor (purpose, minimization, retention)
category: Standards
focus: Purpose limitation, data minimization, storage limitation — an engineering floor, not legal advice
---

# Privacy floor — purpose, minimization, retention

An agent-executable floor for review. It is not a privacy statute, not a determination that any regulation applies, and not legal advice. Two public documents state the same three engineering rules in different vocabularies. Use the rules on every change that collects, copies, logs, or keeps data about a person. Which legal basis allows the collection is a question for counsel.

## The three rules

1. **Purpose.** Name why this data is collected, in terms of the feature that uses it. A collection without a purpose, or a use for a purpose other than the one recorded, is the finding.
2. **Minimization.** Collect and keep the smallest set that purpose needs. A column, a log field, or a test fixture that carries an identifier the feature does not use fails this rule.
3. **Retention.** The data has an end. A table that only grows, or a log of personal data kept without a bound, fails this rule. A legal hold is an end that has been named, not a reason to keep everything forever.

## Where the rules are written down

**NIST Privacy Framework**, version 1.0 (January 2020), is a voluntary map for how an organization organizes privacy risk. The Core functions are Identify-P, Govern-P, Control-P, Communicate-P, and Protect-P. Control-P is where processing is managed, including how much is collected and how long it is kept. Canonical: <https://www.nist.gov/privacy-framework>. Check that site for a newer version before treating 1.0 as the current text.

**GDPR Article 5** states principles for organizations in scope of Regulation (EU) 2016/679, including purpose limitation, data minimisation, and storage limitation, along with lawfulness, fairness, transparency, accuracy, integrity and confidentiality, and accountability. Canonical: <https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679>. This note uses three of those principles as the engineering floor. It does not decide whether a system is in scope, and it does not restate the regulation.

## Review signals

| Signal in the change | Finding |
|----------------------|---------|
| New column, event, or log field stores a personal identifier the feature does not read | Minimization |
| A new collection with no stated purpose | Purpose |
| Personal data reused for a second purpose (analytics, training, a new feature) with no recorded decision | Purpose |
| A store or log of personal data with no retention bound | Retention |
| Personal data committed in fixtures, seeds, or screenshots | Minimization, and it is now in the repository |

## Honest caveats

- Sector rules and special-category data (health, finance, children, precise location) are stricter than this floor. This note does not state them. A passing review against the three rules is not a compliance opinion.
- Counsel names the legal basis. Engineering still applies purpose, minimum, and retention after that basis is chosen. "We have consent" does not license an unbounded extra field.
- Anonymization and pseudonymization are not the same thing. An internal user id is still personal data if it can be tied back to a person.
- Security controls (encryption, access control) are the Protect side. They do not answer purpose or retention. A well-encrypted log kept forever still fails the retention rule.

## Related

- Theme [Security](../Themes/other/security/security-review.md) — the review that should see this floor beside access control.
- [OWASP ASVS](02-OWASP-ASVS.md) — verification requirements, including data protection controls that are not this floor.
- [WCAG](09-WCAG.md) — a different floor. Privacy and accessibility are both user-facing and they are not the same review.
