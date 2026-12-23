---
title: An Introduction to Software Architecture
author: David Garlan and Mary Shaw
url: https://www.cs.cmu.edu/afs/cs/project/able/ftp/intro_softarch/intro_softarch.pdf
year: 1994
category: Paper
focus: Components, connectors, and architectural style
---

# An Introduction to Software Architecture — Garlan and Shaw (1994)

CMU-CS-94-166, January 1994, School of Computer Science, Carnegie Mellon University. The title page also records the essay in *Advances in Software Engineering and Knowledge Engineering*, Volume I (World Scientific, 1993), and as CMU/SEI-94-TR-21. This note is that report. It is not the 1996 textbook *Software Architecture: Perspectives on an Emerging Discipline*.

## The level

Once a system is many parts, algorithms and data structures are no longer the main design problem. The organization of the whole is its own level: gross organization and global control; protocols for communication, synchronization, and data access; assignment of function; physical distribution; composition; scaling and performance; and selection among alternatives. The authors say good engineers already use these words, and that the field does not yet have a shared terminology. The report is an introduction drawn from their CMU course. They say they are leaving out much of the course's material on specification, evaluation, and selection.

## Components, connectors, style

An architecture of one system is a collection of computational components together with a description of their interactions, the connectors. The picture is a graph: nodes are components, arcs are connectors. Connectors may be procedure calls, event broadcasts, database queries, or pipes.

A style is a family of such systems. It determines the vocabulary of components and connectors that can be used, together with constraints on how they combine. Those constraints include topology, such as the absence of cycles, and possibly execution semantics.

## The styles they walk

Pipes and filters. Each filter has inputs and outputs. A pipe carries one filter's output stream to another's input. A filter must not know the identity of the components at the other ends of its pipes. When each filter consumes its entire input as one entity, the pipe no longer streams, and the system is better called batch-sequential. Unix shell pipelines are the familiar case. The style composes, and filters can be replaced. It is a poor fit for interactive problems.

Objects, or abstract data types. A component is a manager of a representation and its operations. Interaction is a procedure call, so the caller must know the callee's identity. That is the cost pipes do not pay. A footnote withholds inheritance from the architectural account: an inheritance relationship organizes types and does not define the interaction between components, so it is not a connector.

Implicit invocation. Components still offer procedures. A component announces events. Other components register procedures against an event. The system, not the announcer, invokes the registered procedures. The Field debugger is their example: it does not know which tools are listening.

Layers. Each layer serves the layer above and is a client of the layer below. The connectors are the protocols that determine how the layers interact. Topology prefers adjacent layers. A layer can hide inner layers except for functions chosen for export. Performance may force a high-level function to couple to a low-level implementation anyway. They say finding the right layers is hard, and that many real protocols bridge several layers of the ISO stack. A layer is less freely reusable than a filter, because it must speak the protocols at both boundaries.

Repositories. A central structure holds the current state, and independent components operate on it. Control splits the style. If input transactions select the processes, it is a traditional database. If the current state of the central structure selects the processes, it is a blackboard.

Interpreters, and a short list of other familiar organizations (main program and subroutine, client-server, state transition, process control), are named and not developed at the same length.

Most real systems mix styles. A component in one style may be built internally in another. A connector may hide a structure of its own. One component may use several connector kinds. A whole level may be restated in another style. Unix pipes already mix a repository, the file system, with the pipeline.

## KWIC, and what the vocabulary does not settle

KWIC is [Parnas 1972](01-On-the-Criteria-to-Be-Used-in-Decomposing-Systems-into-Modules.md) restated with connectors. Garlan and Shaw keep his problem and treat his two decompositions as the first two of four designs. The third is an implicit-invocation variant. The fourth is a pipeline inspired by the Unix index utility. They compare the four on algorithm change, data representation, function enhancement, performance, and reuse. The report does not claim one style wins every column.

Section 5 lists what they did not settle: better taxonomies, formal models, the primitive semantic entities styles are made of, notations and tools, techniques for extracting an architecture from existing code, and the role of architecture in the life cycle. The last claim is that the basic vocabulary can already change how a designer compares alternatives, without waiting for that program to finish. Partial failure of the kind Waldo isolates is not a disadvantage they list under any style.

## The 2000 roadmap, in one paragraph

Garlan's roadmap (*The Future of Software Engineering*, A. Finkelstein, ed., ACM Press, 2000) is not a second catalog and does not replace this report. It calls an architecture a bridge between requirements and implementation: the description exposes some properties and hides others. It names six roles — understanding, reuse, construction, evolution, analysis, and management — and treats network-centric computing as a change in what the components and connectors are, because a part may be owned by someone else and a connector may be a network interaction. The open text is <https://www.cs.cmu.edu/afs/cs/project/able/ftp/roadmap2000/roadmap2000.pdf>. Architectural mismatch (Garlan, Allen, and Ockerbloom, 1995) is cited there and is not fetched for this note.

## Why Mithril cites it

Theme 05 had dependency direction, layers, and ports, and no name for a style. This report is that name. A Clean Architecture layer and a Garlan-and-Shaw layer are not the same sentence: one is a rule about which way source may depend, and the other is a protocol constraint between neighbors. The architecture skill names which layer a finding means, and it refuses inheritance as a connector. The style catalog stays unencoded.

## Pairs with

- [Parnas 1972](01-On-the-Criteria-to-Be-Used-in-Decomposing-Systems-into-Modules.md) — the KWIC changes this report extends with connector styles.
- [Fielding and Taylor 2000](16-Principled-Design-of-the-Modern-Web-Architecture.md) — they say these styles omit data elements.
- [Kruchten 1995](17-Architectural-Blueprints-The-4-plus-1-View-Model.md) — one box-and-arrow picture is not a description. Views, not another style.
- [Waldo 1994](02-A-Note-on-Distributed-Computing.md) — a procedure call that crosses an address space is not the local connector. This report does not make that argument.
