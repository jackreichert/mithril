# Accessibility: Inclusive Interfaces

> **Other · Interfaces.** Making interactive software usable by people who use keyboards, assistive technology, and diverse sensory/motor profiles — WCAG as the floor, semantic HTML as the default. **Skill:** [`skills/accessibility.md`](../../../../skills/accessibility.md) · agent `mithril-accessibility`.

## The idea in one paragraph

Accessibility is whether a person can perceive, operate, and understand the interface, and whether assistive technology can use it. That is POUR, from WCAG, and it is not a coat of paint after the design. Prefer a real button, link, label, or heading over a `div` plus ARIA, unless a custom widget is necessary. Then the WAI-ARIA Authoring Practices set the keyboard and state contract. Color alone never carries meaning, focus has to be visible, and the name, role, and value have to match what the user sees. In this library it is a gate on shipping UI, not a substitute for domain design or a usability test. The Usability guide covers task clarity and watching users. The Security guide covers a CAPTCHA or a timeout that blocks operation.

## The arc

- **POUR.** Perceivable means a text alternative, enough contrast, and meaning that is not color alone. Operable means a keyboard path, visible focus, usable targets, and respect for motion. Understandable means labels, errors, and language. Robust means a name, a role, a value, and markup that assistive technology can trust.
- **HTML first, ARIA second.** ARIA fills a gap that plain HTML does not cover. Misused ARIA gives assistive technology a worse experience than the native element.
- **Forms and dialogs.** These are where the bugs cluster. Check the label, the link from an error to its field, and focus that is moved in, held, and then restored.
- **Automation plus judgment.** Axe and linters catch many failures. A complex widget still needs a person to check it against the Authoring Practices.
- **Product bar.** WCAG 2.2 AA is the default product target. Use a different bar only when the organization states one.

## Key concepts

- WCAG success criteria (AA floor)
- Accessible name / role / value
- Focus management
- APG patterns (dialog, menu, tabs, combobox)
- `prefers-reduced-motion`, contrast, hit targets

## Sources

- WCAG 2.2 (W3C): [`Resources/Standards/09-WCAG.md`](../../../Standards/09-WCAG.md)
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
