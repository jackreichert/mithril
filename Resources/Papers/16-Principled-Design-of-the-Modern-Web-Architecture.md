---
title: Principled Design of the Modern Web Architecture
author: Roy T. Fielding and Richard N. Taylor
url: https://roy.gbiv.com/pubs/webarch_icse2000.pdf
year: 2000
category: Paper
focus: REST as constraints on connectors, with data as an architectural element
---

# Principled Design of the Modern Web Architecture — Fielding and Taylor (2000)

The fetched PDF prints the authors' affiliation as Information and Computer Science, University of California, Irvine. It does not print a journal name, a volume, a DOI, or the words "ICSE" or "TOIT." The year 2000 is the year in the filename and the year of the UCI course that assigned the paper. Fielding's dissertation is the longer work and is not this note. The paper says it presents the rationale, not the standards text.

## Style, and where the constraints fall

They needed an idealized model of how the Web should work before they could judge extensions to HTTP and URIs. That model is REST, Representational State Transfer, a style for an Internet-scale distributed hypermedia system.

A style, in the sentence they take from Perry and Wolf, is a coordinated set of architectural constraints that restricts the roles of architectural elements and the allowed relationships among those elements inside any architecture that conforms. REST tries to minimize latency and network communication and to maximize the independence and scalability of component implementations. It does so by placing constraints on connector semantics where other styles have focused on component semantics.

## Data, resources, connectors

They separate processing elements (components), data elements, and connecting elements (connectors). Unlike a distributed-object style, where data is encapsulated inside processing components, the nature and state of the data elements are a key aspect of REST. A selected link moves information from where it is stored to where it will be used. That is the opposite of moving the processing entity to the data.

The architect has three options for that move: render at the source and send a fixed image; send the data together with a rendering engine; or send the raw data with metadata that names the type, so the recipient chooses the engine. REST is a hybrid. Components transfer a representation, in a format chosen from a set of standard types, selected from the recipient's capabilities and the data's nature. Whether that representation matches the raw source stays hidden.

A resource is any information that can be named: a document, an image, or a temporal service such as today's weather. Connectors — client, server, and cache — encapsulate access and transfer and present an abstract interface. A cache is a connector type, sitting on a client or server connector, not a performance patch added after the architecture.

All REST interactions are stateless. Each request contains all of the information necessary for a connector to understand the request, independent of any requests that may have preceded it. The restriction drops retained per-connection application state, allows parallel processing, lets an intermediary understand a request alone, and puts the facts that affect cache reuse onto the request. Application state, later in the paper, is the set of currently rendered representations on the user agent. Statelessness is not a claim that applications have no state.

The interface resembles a procedure call and is not one. In-parameters are request control data, a resource identifier, and an optional representation. Parameters may stream. The target is a resource, not an implementation identifier.

## Where the deployed Web misses the style

URI as resource identifiers and Internet media types as representation formats match the design. Cookies and frames do not, on their account. A cookie attaches to future requests for a set of resource identifiers, usually an entire site, rather than to the application state. The Back button returns an earlier view, and the next request still carries the cookie, which then misrepresents the application context. Frames can wedge one application's representation inside another. In both cases the failure is application state the user agent cannot manage. The paper does not claim those mechanisms have no local uses. It claims the style predicts the confusion.

## What they say about the neighbors

Garlan and Shaw introduce the research and describe pure styles. Fielding and Taylor say that work differs from Perry and Wolf because it lacks data elements, and that the Web cannot be described without them. A description of libwww or Jigsaw is not a description of the Web. The Web is defined by its standard interfaces and protocols, not by how those interfaces are implemented in a given piece of software. Distributed-object and distributed-file models, they say, set aside resource types that are exactly what break those models' assumptions. Event-based integration pushes whether or not anyone is listening. REST consumers usually pull. C2 is the nearest positive comparison and still lacks the generic resource interface, guaranteed stateless interactions, and intrinsic caching.

The validation they claim is six years of HTTP standardization and deployment of independently developed systems, not a controlled experiment. Protocol syntax is deferred.

## Why Mithril cites it

The microservices essay and Waldo's note do not derive this style. This paper is the derivation: data as an element, and the network allowed to show in the connector. A remote call that looks like a local call is the mistake Waldo names. A request that must carry its own meaning, aimed at a resource, is the constraint this paper adds. The architecture skill requires that shape on an HTTP or resource API. The distributed skill flags the call that needs prior-request application state, or that names an implementation identifier. Cookies, frames, and the rest of the style stay unencoded.

## Pairs with

- [Garlan and Shaw 1994](15-An-Introduction-to-Software-Architecture.md) — the styles this paper says lack data elements.
- [Waldo 1994](02-A-Note-on-Distributed-Computing.md) — local and remote are different kinds of computing. This paper changes the shape of the request. It does not restate his four differences.
- [Kruchten 1995](17-Architectural-Blueprints-The-4-plus-1-View-Model.md) — views of one system. REST is one network style, not a view model.
