---
title: "Architectural Blueprints—The “4+1” View Model of Software Architecture"
author: Philippe Kruchten
url: https://www.cs.ubc.ca/~gregor/teaching/papers/4+1view-architecture.pdf
year: 1995
category: Paper
focus: Four concurrent views plus scenarios, so one drawing is not the architecture
---

# Architectural Blueprints—The “4+1” View Model — Kruchten (IEEE Software, November 1995)

The fetched PDF prints: IEEE Software 12 (6), November 1995, pp. 42–50. Affiliation on the paper: Rational Software Corp. The examples are simplified drawings from a PABX and an air-traffic control system. They illustrate notation. They are not definitions of those systems. The model is explicitly generic. The notations shown (simplified Booch, and the tool he names) are the ones he has used. Another method may replace the logical and process decompositions.

## The complaint

Books and articles try to capture an architecture in one diagram. The boxes then mean several things at once: running programs, chunks of source, physical computers, or logical groupings. The arrows mean compilation dependencies, control flows, or data flows, usually a bit of everything. Stakeholders, a term he attributes to usage at USC, include the end user, developers, system engineers, and project managers. One picture misses some of them.

## The five views

The description is organized around four views, then illustrated by a few use cases, which become a fifth view. The architecture is in fact partially evolved from these scenarios. Perry and Wolf's elements, form, and rationale are applied independently on each view. Architects may pick a style per view, so multiple styles coexist in one system. That is a different claim from a heterogeneous runtime architecture, and it is compatible with one.

**Logical view.** Functional requirements: what the system provides to its users. The system is decomposed into key abstractions, taken mostly from the problem domain. The default style he prefers is one coherent object model for the whole system, avoiding a premature split. A data-driven application may use an entity-relationship diagram instead. End users are the stakeholders. Inheritance is welcome here because type structure is the point of this view. That does not contradict Garlan and Shaw's refusal to treat inheritance as a connector. The two papers are not using one vocabulary.

**Process view.** Concurrency and synchronization: on which thread of control the main abstractions of the logical view run. Several styles from Garlan and Shaw's taxonomy can fit this view. Integrators, concerned with performance and scalability, are the stakeholders he pairs with it. Putting threads onto the class diagram is the original mistake in miniature.

**Development view.** The static organization of the software in its development environment. It is the basis for allocating requirements and for the work of programmers and managers. He recommends a layered style for this view, on the order of four to six layers. Those layers organize construction and ownership. They are not, by themselves, the runtime connectors of the process view, and they are not the physical network.

**Physical view.** The mapping of the software onto the hardware, and its distributed aspect. Processors, devices, and the links among them. System engineers, concerned with topology and communications, are the stakeholders. A logical component, a process, and a machine are three mappings. The paper's complaint is that one picture usually fuses them.

**Scenarios.** A small set of use cases. They illustrate the four blueprints and, because the architecture evolves from them, they are also a design driver. They are not a summary drawn afterward.

The article does not define pipes, layers, or remote calls. It says those choices live in particular views. Nothing here is a release process. The development view's layers can be mistaken for a platform diagram. The paper's layers are a static organization of software. No comparison of projects with and without the model is offered.

## Why Mithril cites it

Theme 05 described one inward-pointing structure. It did not say that a logical object, a thread, a source module, and a machine are four mappings. The Dependency Rule is a rule about source-code direction. It lives most naturally in the development view and the logical view. It does not answer the process view or the physical view. The architecture skill uses the development-view count, about four to six, so a "layer" finding names its sentence. The five pictures are not required.

## Pairs with

- [Garlan and Shaw 1994](15-An-Introduction-to-Software-Architecture.md) — the style vocabulary. Kruchten cites that essay and then offers views rather than another style.
- [Parnas 1972](01-On-the-Criteria-to-Be-Used-in-Decomposing-Systems-into-Modules.md) — module criteria sit most naturally in the development view.
- [Fielding and Taylor 2000](16-Principled-Design-of-the-Modern-Web-Architecture.md) — data and connectors can be drawn as views. This article does not derive them.
- [Waldo 1994](02-A-Note-on-Distributed-Computing.md) — the local-versus-remote decision belongs on the physical view and in the process view's interfaces. One arrow for both repeats the mistake this article starts from.
