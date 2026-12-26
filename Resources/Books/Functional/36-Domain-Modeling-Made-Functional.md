---
title: Domain Modeling Made Functional
author: Scott Wlaschin
year: 2018
category: Functional
focus: DDD + FP, type-driven design, algebraic data types, making illegal states unrepresentable, Result error chaining
---

# Domain Modeling Made Functional — Scott Wlaschin (2018)

An F# order-taking case study that uses the type system as the domain model. The PDF has thirteen chapters in three parts. The ideas transfer to any language with records and a way to say “this or that.” The code is F#. The word “railway” is not in this file. Errors are modeled as a `Result` with `Ok` and `Error`, then chained.

## Per-chapter summary

### Part I — Understanding the Domain

### Ch 1 — Introducing Domain-Driven Design

A developer’s job, in the opening claim, is to solve a problem through software, which means the problem has to be understood before the types or the tables. Domain-driven design here starts from a shared mental model between the people who know the business and the people who will encode it. Event storming is the concrete workshop: orange stickies for things that happen in the business, then commands that cause them, then the questions those events raise. The flood of events is partitioned into subdomains and bounded contexts so that one word is not forced to mean two things. A ubiquitous language is the rule that the words in that context are the words in the code. The mix-up is a bounded context with a project boundary or a database. The boundary is a language boundary. The consequence of one giant context is a model pulled in two directions by two groups, and a word like “order” that means a different thing in each conversation and the same type in the code.

### Ch 2 — Understanding the Domain

Stay in the problem long enough to write it down in the domain’s words. The failure mode is jumping to a schema or a class hierarchy because those are what a developer knows how to draw. Interview the expert. Capture a workflow as a sequence of business events and the data that has to be true at each step. Optional values, constraints, and mutually exclusive cases are part of the domain and should stay visible in the notes. Flattening them into strings and nulls is a design choice that throws information away before the type system ever sees it. Documentation in this chapter is plain text the expert can argue with, not a diagram of services. The mix-up is a requirements list with an understanding of the workflow. A list of fields on an order form is not the lifecycle of an order. The consequence of a database-shaped model this early is that every later type inherits the nulls and the missing cases, and the compiler cannot complain about a state the business said could not happen.

### Ch 3 — A Functional Architecture

The documented workflows have to become a shape. Each bounded context is an autonomous component with its own model, talking to other contexts by explicit messages, commands in and events out, rather than by sharing a database and a set of tables. Inside a context, a workflow is a function from input to output. The architecture that keeps that function honest is the onion: domain types and decisions in the center, input and output and persistence at the edges. Dependencies point inward. The center does not call the database to compute a price. The mix-up is a bounded context with a layer in a single process that still shares a mutable global model. Autonomy is about being able to change one context’s language without a meeting about every caller’s tables. The consequence of a shared database as the integration strategy is that the ubiquitous language collapses back into the column names, and the workflow function cannot be read without the persistence technology.

### Part II — Modeling the Domain

### Ch 4 — Understanding Types

Algebraic types are the vocabulary the rest of the modeling uses. A product type, a record or a tuple, means AND: a name is a first name and a last name. A sum type, a discriminated union, means OR: a payment method is cash or card, and those are different shapes. Types compose, so a record may contain a union and a union may contain records. The function arrow is the third constructor: a workflow is a type from its input to its output. Optional values are a sum with a missing case, not a null that every field silently allows. A `Result` is introduced here as a sum of `Ok` and `Error`, so a failure that the business expects is visible in the signature instead of being an exception the type hides. The mix-up is a sum with a product. An `Order` that has every possible field for every possible state is a product pretending to be a choice, and illegal combinations are representable. The consequence is validation scattered in `if` statements that the compiler will not keep complete.

### Ch 5 — Domain Modeling with Types

The ubiquitous language becomes type names. A workflow’s data is not a handful of strings. An `OrderId` or an email address is its own type even when, underneath, it is a string, because a function that takes `OrderId` cannot be passed a customer name by accident. Those wrappers are single-case unions. Choices in the domain become unions: different shapes of order line, different payment methods. A whole workflow can be given a type before any function body exists, and that signature is a specification the expert can read if the names are the expert’s names. The mix-up is a wrapper type with a class hierarchy. The point is not inheritance. It is to stop primitive values from being interchangeable. The consequence of `string` everywhere is that the compiler will accept a swapped argument, and the mix-up will surface as bad data in a later workflow that trusted its inputs.

### Ch 6 — Integrity and Consistency in the Domain

Making illegal states unrepresentable is the design rule. If an email address cannot be empty, the type that flows through the domain should not be able to hold an empty one. A smart constructor is a function that validates and only then returns the wrapped type. Callers outside the module cannot build the wrapper by hand. The check happens at the edge. Inside, code takes the constrained type and does not re-validate. Integrity of an aggregate is local: the order’s lines and its total live in one boundary. Consistency across aggregates is a different, explicit problem and is not solved by a bigger object. The mix-up is a constrained type with a validation method people are supposed to remember to call. If the illegal value is still representable, someone will construct it. The consequence is a domain function that must assume its inputs are hostile, which means the type signature lied about what the workflow receives.

### Ch 7 — Modeling Workflows as Pipelines

A workflow is a pipeline of states, each a distinct type. An unvalidated order goes in one end. A validated order, a priced order, and the events to emit come out of successive functions. The type of each function is the state transition. You can write the signatures for the whole pipeline before the bodies, and the gaps are the design. Effects and failures belong in those signatures too: a dependency such as a product-code check is an argument, not a hidden call, and a step that can fail does not return the same type as a step that cannot. The mix-up is a pipeline with a class that mutates one order object through statuses stored as flags. Flags combine into states the business does not have. The consequence of one mutable order type is that a function can price an order that was never validated, and the compiler will not notice.

### Part III — Implementing the Model

### Ch 8 — Understanding Functions

The implementation language is functions as values. A function can be passed into a workflow as a dependency, returned, and composed. Currying and partial application are how an F# function that needs a checker and an order is turned into a function that needs only the order, once the checker has been supplied. That is dependency injection without a container. Total functions, which have a defined result for every input in their type, are the standard the signatures were aiming at. Side effects are the enemy of that reading, so the chapter keeps I/O out of the functions that are about to be composed. The mix-up is partial application with a hidden service locator. The dependency is still an argument. It is just applied earlier. The consequence of burying the dependency is a signature that no longer matches the specification from chapter 7, so the pipeline’s picture becomes a lie.

### Ch 9 — Implementation: Composing a Pipeline

The empty signatures get bodies, and the bodies are composed in domain order. A validated order is the only thing the pricer accepts, so the pricer cannot be wired in front of validation. Dependencies are applied at the edge of the composition, in one place that builds the workflow, which keeps the inside functions small and makes the whole workflow testable by passing fakes. The awkward part is shape. A step that returns a bare order does not fit a step that returns a choice, and a step that is asynchronous does not fit a step that is not. The chapter gets as far as composition can go before those mismatches dominate, and it says so. The mix-up is a green unit test of each step with a composed workflow. Separately correct functions that do not fit together are not a workflow. The consequence is a design that looked done in the type diagram and cannot be assembled, which is the signal to model the error path instead of throwing.

### Ch 10 — Implementation: Working with Errors

Expected failures are part of the type. A step returns `Result`, with the success value in `Ok` and a domain error in `Error`. The domain errors are themselves a union: the ways this workflow is allowed to fail, not a string and not every exception the platform can raise. Composition uses functions that know about the two cases. One maps over the success and leaves the error alone. One chains a function that itself returns a `Result`, and stops at the first error so later steps do not run on bad data. Different steps fail with different error types, so the errors have to be mapped into a common union before the steps can be chained. Infrastructure failures, such as a remote timeout, are a choice: adapt them into that union, or let them remain exceptional, depending on whether the workflow can do something about them. The mix-up is `Result` with every possible fault. A programmer error and a card rejection are not the same kind of outcome. The consequence of exceptions for expected cases is a signature that says the function always returns an order, which is the lie chapter 4 was written to prevent.

### Ch 11 — Serialization

The types inside the domain are not the types on the wire. A single-case union, a sum, and a missing value have structure that JSON does not share. Data transfer objects are the simple, stable shapes at the boundary. Mapping functions convert domain values to those objects and back, and they are the place where validation runs on the way in, because the outside world does not produce `OrderId`. It produces strings. Serializing the domain types directly couples every internal rename to every client. The mix-up is a DTO with a domain type that was “just easier to annotate.” The consequence is that a change to a workflow’s internal state, which should be free inside the bounded context, breaks a contract you did not mean to publish, or forces you to keep an illegal state representable so the serializer can round-trip it.

### Ch 12 — Persistence

The domain stays persistence-ignorant. A workflow returns events or data. Infrastructure, at the edge, stores them. Relational tables line up with collections of records more naturally than with an object graph, and the mapping is explicit rather than hidden in a session that mutates entities. A document store can store a structure closer to the aggregate, and that convenience is not a reason to let the store’s nulls leak inward. Transactions line up with consistency boundaries: one aggregate, one transaction. Queries that serve a screen are allowed to bypass the write model. They are not an excuse to put SQL inside a pricing function. The mix-up is a repository that returns domain objects with an ORM entity used as the domain object. The consequence of the entity-as-domain is that lazy loads and change trackers become part of the ubiquitous language, and the workflow can no longer run without a database.

### Ch 13 — Evolving a Design and Keeping It Clean

Requirements change, and the type-driven pipeline is judged by how a change moves through it. Adding a shipping charge, a promotion code, or a new way for a line to look is a new case on a union, a new field on a record, or a new stage in the pipeline. The compiler then finds every place that built the old shape or matched the old cases. That is the point of having made the illegal states unrepresentable: a new legal state is a compile error until it is handled, not a silent blank in a report. The chapter also says what not to do when the model grows. Do not widen a context until two languages share a type, and do not let a one-off rule puncture the onion. The mix-up is a compiler error with a design failure. The error is the tool showing you the consequences of a change you already decided to make. The consequence of weakening the types to silence it is a return to the flag-filled order, where the next change will not be announced at all.
