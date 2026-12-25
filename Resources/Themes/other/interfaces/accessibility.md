# Accessibility: Inclusive Interfaces

> **Other · Interfaces.** Making interactive software usable by people who use keyboards, assistive technology, and diverse sensory/motor profiles — WCAG as the floor, semantic HTML as the default. **Skill:** [`skills/accessibility.md`](../../../../skills/accessibility.md) · agent `mithril-accessibility`.

## The idea in one paragraph

Accessibility is not a coat of paint after design: it is **whether the interface is perceivable, operable, understandable, and robust** (POUR — WCAG). The durable rule is *prefer platform semantics* — real buttons, links, labels, and headings — over reinventing widgets with `div` and ARIA. When custom widgets are necessary, WAI-ARIA Authoring Practices define the keyboard and state contracts. Color alone never carries meaning; focus must be visible; names/roles/values must match what users see. In this library, a11y sits with verification (like review and security): it is a gate on *shipping UI*, not a substitute for domain design or usability testing. Cross-link Theme 20 for task clarity and user observation, and Theme 12 when "security" controls (CAPTCHA, timeout) break operable access.

## The arc

- **POUR** — Perceivable (text alternatives, contrast, not color-only); Operable (keyboard, focus, targets, motion); Understandable (labels, errors, language); Robust (name/role/value, valid semantics).
- **HTML first, ARIA second** — ARIA fixes gaps; misuse creates *worse* AT experiences than plain HTML.
- **Forms and dialogs** — the highest bug density: labels, error association, focus trap/restore.
- **Automation + judgment** — axe/linters catch many issues; complex widgets need human APG review.
- **Product bar** — WCAG 2.2 AA is the default product target unless the org states otherwise.

## Key concepts

- WCAG success criteria (AA floor)
- Accessible name / role / value
- Focus management
- APG patterns (dialog, menu, tabs, combobox)
- `prefers-reduced-motion`, contrast, hit targets

## Sources

- WCAG 2.2 (W3C) — [`Resources/Standards/09-WCAG.md`](../../../Standards/09-WCAG.md)
- WAI-ARIA Authoring Practices (APG)
- HTML semantics (buttons, links, forms, landmarks)
- Inclusive design practice (GOV.UK / Inclusive Components patterns)

## What the skill encodes

- [ ] Keyboard path for primary tasks
- [ ] Labels and errors programmatically associated
- [ ] Contrast and non-color-only status
- [ ] Custom widgets named and operable
- [ ] Modals manage focus correctly

## Connects to

[Usability](usability.md) (task clarity and direct user observation complement the accessibility floor) · [Readable Code](../../code-quality/readable-code.md) (names for humans include AT users) · [Code Review](../verification/code-review.md) (UI CL review dimensions) · [Security](../security/security-review.md) (don't break a11y with hostile UX) · [Specification](../verification/specification-by-example.md) (acceptance examples should include AT-critical flows when relevant).
