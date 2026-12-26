# Delivery: Making Releases Boring

> **Systems design.** The path from commit to production as an engineered system: one pipeline, trunk-based flow, environment-borne config, flags with expiry dates, migrations that never require downtime — and the four numbers that prove it's working. **Skill:** [`skills/delivery.md`](../../../skills/delivery.md) · agent `mithril-delivery`.

## The idea in one paragraph

Releases hurt when they are large and rare, because each deploy is a special event. Continuous Delivery inverts that. One pipeline promotes the same artifact so often that deployment is ordinary. The mix-up is a speed-versus-stability trade, or a binary rebuilt in each environment. Trunk-based flow, config in the environment, flags with an owner and an expiry, and expand-contract migrations keep the trunk releasable. This edition of Accelerate groups delivery performance as high, medium, and low. High performers do not trade stability for speed. A walking skeleton is how a new system earns that path before the business behavior is real.

## The arc (how the ideas build)

- **Deploy the skeleton before the flesh** (GOOS ch. 4; Pragmatic Programmer tracer bullets; [test-first](../other/verification/test-first.md)). A walking skeleton is a thin path through every major layer, deployable, with a test that proves the path, before the business behavior is real. Tracer bullets are that slice in the real environment, kept and adjusted. A prototype answers one question and should not become the product.
- **One pipeline, one artifact** (Humble & Farley ch. 5-7). Every commit enters the same pipeline, and the binary built at the commit stage is the binary that is promoted. The commit stage is the fast gate, on the order of ten minutes, which is where [gates and metrics](../other/verification/gates-and-metrics.md) live. Acceptance then runs the [specification by example](../other/verification/specification-by-example.md) specs against a deployed system. Rebuilding per environment tells the "works in staging" lie, because config is an input to that same artifact.
- **Trunk-based flow** (Fowler/Hammant; *Software Engineering at Google* ch. 16). Branches live hours to days. Deferred integration is deferred conflict. The trunk stays releasable. A change too big for one merge uses Branch by Abstraction, from [smells, refactoring, and legacy rescue](../code-quality/smells-refactoring-and-legacy.md): introduce a seam, run old and new behind it, and delete the old one on the mainline (*Continuous Delivery* ch. 13).
- **Config from the environment; parity everywhere** (12-Factor, 2011). Factor III puts config in the environment, never in code and never in a committed file. A secret in the artifact is a finding at [security review](../other/security/security-review.md) severity. Factor X keeps dev, staging, and production on the same kind of backing service. Dev SQLite against prod Oracle is a bug, and a snowflake environment cannot be reproduced.
- **Flags are scoped debt** (Hodgson). The four kinds are release, experiment, ops, and permission, and each has a different lifetime and testing burden. A release flag deploys dark and enables later. Experiment flags compare, ops flags kill a path, and permission flags gate a cohort. Every flag has an owner and an expiry, because the combinations grow as 2^n states nobody tests.
- **The database releases on its own schedule** (Humble & Farley ch. 12; Nygard ch. 18). Expand first so the old code still tolerates the new shape, deploy the new code, and contract in a later release. A destructive one-step change makes rollback false, because the previous binary cannot read the new data. Migrations are versioned, forward-only scripts in the repo. Nygard's notes follow 2007, and chapter 18 says a release should not hurt: old and new versions overlap, and a migration cannot lock the store overnight.
- **Measure with the four keys** (Forsgren, Humble & Kim, *Accelerate*). The four keys are delivery lead time from commit to production, deployment frequency, time to restore, and change-fail rate. This edition's groups are high, medium, and low, and high performers do not trade stability for speed. The capabilities, including loosely coupled architecture in the [architecture guide](architecture-boundaries-and-resilience.md), predict that result through regression, on a latent construct of lead time, deployment frequency, and time to restore. Change-fail rate correlates strongly and sits beside that construct, and the numbers diagnose the system, never rank the people.
- **SLOs, golden signals, error budgets** (SRE; [performance and operability](performance-and-operability.md)). Latency, traffic, errors, and saturation are the four golden signals, an SLI is a measurement a user would recognize, and an SLO is a target on that indicator over a window. The error budget is the allowed shortfall. While it remains, risky change is acceptable, and when it is gone, reliability work comes first. High-cardinality events, and a trace of events that share an identity across processes, answer a new question without logging personal data.
- **Supply chain is delivery surface** (OWASP A08; SLSA/SBOM note). Pin versions, commit lockfiles, and treat the pipeline as a trust boundary. Pipeline definitions are production code. A provenance gap is both a delivery finding and a security finding.

## Key concepts & frameworks

- **Walking skeleton / tracer bullet.** Pipeline-first development. Features ride an already-working path. A prototype is not that path.
- **Build once, promote everywhere.** The artifact stays the same across environments. Config is an input.
- **Trunk-based development.** Short-lived branches, daily integration, an always-releasable trunk. Branch by Abstraction carries the change that will not fit in one merge.
- **12-Factor config and parity.** Environment-borne config. No snowflakes. Secrets never in artifacts.
- **The flag taxonomy** (release / experiment / ops / permission). Owner, tests, and expiry on each flag.
- **Expand-contract.** Schema evolution without downtime. Deploy stays decoupled from the destructive step.
- **The four keys.** Deployment frequency, delivery lead time, change-fail rate, and time to restore. This edition's groups are high, medium, and low. Speed and stability rise together.

## The sources

- ★ [**Continuous Delivery** — Humble & Farley](../../Books/Engineering-Culture-Process/19-Continuous-Delivery.md). The pipeline, build once, the commit stage, and expand-contract (ch. 12). Branch by Abstraction is ch. 13.
- ★ [**Accelerate** — Forsgren, Humble & Kim](../../Books/Engineering-Culture-Process/25-Accelerate.md). The four keys and the capability model. This edition's groups are high, medium, and low. The prediction was tested with regression.
- [**Trunk Based Development** — Fowler/Hammant](../../Articles/Martin-Fowler/11-Trunk-Based-Development.md). Branch-lifetime discipline. (Feature-flag taxonomy: Hodgson's *Feature Toggles* on martinfowler.com, cited in the master list.)
- [**The Twelve-Factor App**](../../Standards/03-The-Twelve-Factor-App.md). Config (III), build/release/run (V), processes (VI), dev/prod parity (X), and logs (XI).
- [**Software Engineering at Google**](../../Books/Engineering-Culture-Process/18-Software-Engineering-at-Google.md). Chs. 16, 22-24: version control, large-scale changes, CI/CD at scale. The note stops at chapter 25.
- [**Release It!** — Nygard](../../Books/Domain-Systems-Design/13-Release-It.md). Ch. 18 Adaptation, in notes that follow the 2007 edition: releases should not hurt, old and new versions overlap, and a migration cannot lock the store overnight.
- [**GOOS** — Freeman & Pryce](../../Books/Testing/15-Growing-Object-Oriented-Software-Guided-by-Tests.md). Ch. 4: the walking skeleton.

## What the skill encodes (operational checklist)

- [ ] Every commit rides the same pipeline; environment-specific build steps or rebuilt artifacts → finding.
- [ ] Branch age audited: long-lived feature branches flagged, with Branch by Abstraction as the prescribed alternative.
- [ ] Config in code (URLs, credentials, environment conditionals compiled in) → 12-Factor finding; secrets get [security review](../other/security/security-review.md) severity.
- [ ] New flags carry category, owner, and expiry; expired or orphaned flags are debt findings.
- [ ] Migrations reviewed for expand-contract: any step that breaks the *previous* release's code is a zero-downtime violation.
- [ ] Destructive migration steps (drop, rename-in-place) only in a later release than the code that stops needing them.
- [ ] Deploy scripts/pipeline definitions in version control, reviewed like code. They are code, and they are A08 attack surface.
- [ ] Readiness framed in the four keys: what does this change do to lead time, failure rate, and recovery?
- [ ] New endpoints/services carry golden signals + SLO/error-budget story ([performance and operability](performance-and-operability.md)).
- [ ] Lockfile/CI/provenance gaps flagged as delivery + security findings.

## Connects to

[Gates & Metrics](../other/verification/gates-and-metrics.md) (the commit stage is where the gates live) · [Specification by Example](../other/verification/specification-by-example.md) (the acceptance stage) · [Smells, Refactoring & Legacy Rescue](../code-quality/smells-refactoring-and-legacy.md) (Branch by Abstraction keeps trunk-based honest) · [Security](../other/security/security-review.md) (the pipeline as supply-chain attack surface) · [Persistence](persistence.md) (expand-contract meets the data layer's transaction realities) · [Performance & Operability](performance-and-operability.md) (USE, golden signals, SLOs).
