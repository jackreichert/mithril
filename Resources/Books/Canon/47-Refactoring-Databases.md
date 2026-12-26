---
title: Refactoring Databases — Evolutionary Database Design
authors: Scott W. Ambler, Pramod J. Sadalage
year: 2006
category: Canon
focus: behavior-preserving schema change, transition windows, database smells, structural and data-quality refactorings
---

# Refactoring Databases — Ambler & Sadalage (2006)

Local copy: none. This note is from public chapter guides, not a local book.

Fowler's refactoring changes program structure without changing observable behavior. A database is shared, so the same word adds a constraint the code catalog does not have: other applications, reports, and jobs may still read the old shape after you deploy. A database refactoring is a small semantics-preserving schema change plus a transition window in which both shapes exist and stay in sync. A change that alters results is a transformation, and the book keeps that word separate.

### Ch 1 — Evolutionary Database Development

Treat the schema as something that changes in small steps with the application, not as a model that is finished before coding and then frozen. You learn what the data means by shipping behavior against it. A big-bang cutover is the database form of a rewrite: a long design, a long freeze, and one weekend in which every reader must be right. Students hear "evolutionary" as "no design," or they hear a modeled schema as permission to stop changing it. The design still has to be deliberate. It is deliberate every week instead of once. The consequence of the frozen model is a pile of columns that mean two things, because the alternative was a project nobody would schedule. The model still exists. It is revised in the same rhythm as the code that uses it.

### Ch 2 — Database Refactoring

A database refactoring is a small change to the schema that improves its design and preserves behavioral semantics for every client, not only for the application in your repository. It is not a code refactoring with a different noun. Code callers fail at compile time. Schema clients include a report, a second service, and an ad hoc query. The catalog groups moves into structural, data quality, referential integrity, architectural, and method refactorings, and it names smells such as a column doing two jobs, redundant data, and fear of touching a shared table. Students use "refactoring" for any migration. The consequence is a behavior change that ships under a word that promised it would not change behavior. If you cannot name the clients whose results must stay the same, you cannot claim the word.

### Ch 3 — The Process of Database Refactoring

Confirm that the change really preserves behavior, then implement the new schema beside the old one rather than in its place. Migrate existing rows, keep the two shapes in sync for a stated transition, update every program you can find, and only then remove the old shape. Put the migration in version control with the code that depends on it, and tell the other owners the old shape is deprecated. Students collapse this into one deploy that adds the new column, rewrites the rows, and drops the old column. That is a cutover. The consequence of skipping the window is an outage in a client you did not know you had, discovered as a broken job rather than as a review comment.

### Ch 4 — Deploying into Production

Production is where the shared-database constraint becomes a release plan. You often cannot deploy the schema change and every reader of that schema in one atomic step, especially when another team owns a reader. The transition window, with an end date, is the deployment. Dropping the old column in the same release that stops your service from writing it assumes you are the only writer and the only reader. Students treat the migration tool's success as the release's success. The tool moved your rows. It did not update a spreadsheet query in another department. The consequence is a green deploy and a Monday-morning failure in a client that still selects the old name. Announce the end of the window when you open it, or the old shape becomes permanent.

### Ch 5 — Database Refactoring Strategies

Choose the smallest refactoring that removes the smell you actually have, and sequence the steps so each one is deployable on its own. A rename that also splits a table and also adds a constraint is three releases pretending to be one. Shared ownership is part of the technique: find the report, the second service, and the analyst's extract before the contract step. Politics, in this chapter, means that search, not an argument about the ideal model. Students start from the target diagram and work backward into a flag day. The consequence is a perfect schema that cannot be reached by any intermediate schema the other owners can run. A sequence of deployable steps is the strategy. The target picture is not.

### Ch 6 — Structural Refactorings

Structural moves change shape and keep meaning: rename, split, merge, move, or drop a column or table, introduce a surrogate key, replace one column with a table. Each is a refactoring only while existing readers still observe the old behavior through the transition, usually through a view, a trigger, or a synchronized column. A rename that breaks every query the moment it lands is a drop, followed by a hope that someone will fix the queries. Students call the breaking rename a refactoring because the new name is clearer. Clarity for the next reader is not semantics for the current reader. The consequence is a production query that fails on an identifier your release notes already renamed. Keep the old name alive until the last reader you can find has moved.

### Ch 7 — Data Quality Refactorings

Data-quality moves clean values rather than tables: one format where two had been stored, a single code, a default, a constraint that states an invariant the application already relied on. A constraint that rejects rows the current system stores is not in this chapter's sense a refactoring. It changes which writes succeed. That cleanup is a transformation until the new rule is an explicit requirement, and it is sequenced apart from the structural move so a failure has one cause. Students add `NOT NULL` in the same change as a rename and call the whole thing hygiene. The consequence is a deploy that fails on old rows, or succeeds and then rejects a writer that was allowed to omit the value yesterday.

### Ch 8 — Referential Integrity Refactorings

These moves make relationships the database already assumed into something the schema states: introduce a foreign key, introduce a lookup, add a cascading delete, or drop a constraint that is no longer true. Adding a foreign key that current rows violate does not preserve behavior until those rows comply or are deliberately removed. Fix the data as its own step, then add the constraint. A cascade that deletes rows the application used to keep is not a refactoring. It is a new behavior hiding in a clause. Students enable cascades because the diagram looks more relational. The consequence is a parent delete that quietly removes children a report still needed. A constraint the current rows violate is a behavior change waiting for a data fix.

### Ch 9 — Architectural Refactorings

Architectural moves change how programs reach the data. Encapsulate a table with a view so callers can leave the physical table. Introduce an index when the access path is part of the design you mean to keep. Move a method into the database or out of it. The point is a seam between callers and the store, the same reason a repository exists, so the next structural change does not edit every caller. Students treat an index as a performance patch outside design, or they put business rules in a trigger because the database is "closer to the data." The consequence of no seam is that every later rename becomes a flag day. The consequence of a hidden method is a rule the application tests do not run.

### Ch 10 — Method Refactorings

Stored procedures and functions refactor the way a function refactors: rename, reorder parameters, replace a body in small steps that keep callers working. The transition is an old signature that delegates to the new one until every caller has moved. Dropping the old signature in the same change as the new body is a breaking API change that happens to live in the database. Students forget that a procedure has clients outside the release they are shipping, including a job scheduler and a report tool. The consequence is a caller that still passes the old argument order and writes the wrong column, which is worse than a failure to compile. Leave the old signature in place, delegating, until those external callers have moved.

### Ch 11 — Transformations

A transformation changes what the system does. Inserting new data, introducing a column that new behavior depends on, or making a column non-nullable when stored rows are null are transformations. They are in their own chapter so a team stops using "refactoring" for a migration that changes results. A release may contain both. They stay separate changes, which is the two-hats rule at the schema. Students want one migration file because the database tool thinks in scripts. One file can hold two transactions of intent. The consequence of blending them is a rollback that cannot undo the behavior change without also undoing a safe rename, or a review that cannot tell which half was supposed to preserve semantics. Review them as two changes even when one tool applies them in one script.

## Why it belongs in Mithril

- **Refactor:** the behavior-preserving definition extends to schema only while a transition still serves old readers.
- **Persistence:** the window is the missing half of expand-contract when the database is shared.
- **Limits:** the 2006 mechanics are often triggers on one database. The rule that transfers is the window, not a dialect.

## Sources read

- https://www.informit.com/store/refactoring-databases-evolutionary-database-design-9780321293534
- https://www.pearson.com/en-us/subject-catalog/p/refactoring-databases-evolutionary-database-design/P200000009235/9780321774514
- https://agiledata.org/essays/databaseRefactoring.html
