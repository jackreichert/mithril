---
title: Refactoring Databases — Evolutionary Database Design
authors: Scott W. Ambler, Pramod J. Sadalage
year: 2006
category: Canon
focus: behavior-preserving schema change, transition windows, database smells, structural and data-quality refactorings
---

# Refactoring Databases — Ambler & Sadalage (2006)

Fowler's *Refactoring* changes the structure of code without changing observable behavior. This book applies that definition to a relational schema, and then states the constraint the code catalog does not have: a database is shared. Other applications, reports, and batch jobs may still be reading the old shape after one team has deployed. A database refactoring is therefore a small, semantics-preserving schema change plus an explicit transition window in which both shapes exist and stay in sync. Transformations, which change behavior, are catalogued separately so a migration is not called a refactoring when it is really a feature. Listed for the persistence and refactor themes. Skill integration follows.

## Per-chapter summary

### Ch 1 — Evolutionary Database Development

Treat the schema as something that changes in small steps with the application, rather than as a model that is finished before coding and then frozen. Evolutionary change is how a living system absorbs what it learns. A big-bang schema cutover is the database form of the rewrite this library already rejects.

### Ch 2 — Database Refactoring

A database refactoring is a small change to the schema that improves its design and preserves behavioral semantics. It is not a code refactoring with a different noun, because the schema has many clients and cannot flip in one deploy. The book groups the catalog into structural, data quality, referential integrity, architectural, and method refactorings, and it names schema smells such as a column or table doing two jobs, redundant data, and fear of changing a shared table.

### Ch 3 — The Process of Database Refactoring

Confirm that the change really preserves behavior, then implement the new schema beside the old one rather than in its place. Migrate existing data, keep the two shapes in sync for the transition, and update every program that touches the schema before the old shape is removed. Put the migration in version control with the code that depends on it, and announce the deprecation to the other owners.

### Ch 4 — Deploying into Production

Production is where the shared-database constraint becomes a release plan. You often cannot deploy the schema change and every reader of that schema in one atomic step. The transition window, with a stated end, is the deployment. Dropping the old column in the same release that stops writing it is how a "refactoring" takes an outage in someone else's job.

### Ch 5 — Database Refactoring Strategies

Choose the smallest refactoring that removes the smell you actually have, and sequence the steps so each one is deployable on its own. Shared ownership is part of the technique: a report, a second service, or an ad hoc query may be the client you do not see in your repository. Politics here means finding those clients before the contract step, not winning an argument about the ideal model.

### Ch 6 — Structural Refactorings

Structural moves change shape: rename, split, merge, move, or drop a column or table, introduce a surrogate key, or replace a column with a table. Each one is a refactoring only while existing readers still observe the old behavior through the transition. A rename that breaks every query the moment it lands is a drop, not a refactoring.

### Ch 7 — Data Quality Refactorings

Data-quality moves clean values rather than shape: one format, a standard code, a default, a constraint that makes an invariant the database already relied on into something the schema states. A constraint that rejects rows the current system stores is a behavior change. That cleanup is a transformation until the new rule is an explicit requirement, and it is sequenced apart from the structural move.

### Ch 8 — Referential Integrity Refactorings

These moves make relationships explicit: introduce or drop a foreign key, introduce a lookup table, add a cascading delete. Adding a foreign key that current rows violate does not preserve behavior until those rows comply. Fix the data as its own step, then add the constraint. A cascade that deletes rows the application used to keep is not a refactoring.

### Ch 9 — Architectural Refactorings

Architectural moves change how programs reach the data. Encapsulate a table with a view so callers can leave the physical table. Introduce an index. Move a method into the database or out of it. The point is a seam between the domain and the store, the same reason a repository exists, so the next structural change does not edit every caller.

### Ch 10 — Method Refactorings

Stored procedures and functions refactor the way Fowler refactors a function: rename, reorder parameters, replace a body in small steps that keep callers working. The transition is an old signature that delegates to the new one until every caller has moved. Dropping the old signature in the same change as the new body is a breaking API change that happens to live in the database.

### Ch 11 — Transformations

A transformation changes what the system does. Inserting data, introducing a column that new behavior depends on, or making a column non-nullable when stored rows are null are transformations. The book puts them in their own chapter so teams stop using "refactoring" for a migration that changes results. A release may contain both a refactoring and a transformation. They stay separate changes, which is the two-hats rule at the schema.

## Critiques worth knowing

- **The recipes are from 2006.** Many transition mechanics in the book are triggers and dual writes on a single relational database. The rule that transfers is the window, not a particular trigger dialect. Online schema-change tools and expand-contract migrations are how teams implement that rule now.
- **Behavior is harder to pin down than in code.** A function has callers you can compile. A schema has reports, notebooks, and a second service in another repository. "Semantics preserved" includes those clients. If you have not found them, you have not finished the refactoring.
- **It is not a performance book and it is not DDIA.** Introduce Index is in the catalog as a design move. Whether the index matches the query is *SQL Performance Explained*. Isolation, replication, and distributed online schema change are outside this book's scope.
- **Pairs with Continuous Delivery chapter 12.** Expand, migrate, contract is the same deployment contract. This book is the catalog of which schema moves deserve that treatment, and the warning that a behavior-changing data fix is a different hat.

## Why it belongs in Mithril

- **Refactoring:** extends the behavior-preserving definition from functions to schema, and keeps transformations out of that word.
- **Persistence:** the transition window is the missing half of expand-contract when the database is shared.
- **Listed, not yet a skill rule.** The persistence and refactor skills do not yet encode this catalog. The summary is the source until they do.
