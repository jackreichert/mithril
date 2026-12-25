---
title: Design Patterns — Elements of Reusable Object-Oriented Software
authors: Gamma, Helm, Johnson, Vlissides ("Gang of Four")
year: 1994
category: Canon
focus: Creational, structural, behavioral patterns
---

# Design Patterns (GoF) — Gamma, Helm, Johnson, Vlissides (1994)

A catalog of 23 arrangements that had already worked more than once, so a designer can reuse the decision and not only the class diagram. The examples are C++ and Smalltalk. The exam answer is the force, the structure, and the consequence.

### Ch 1 — Introduction

The first cut at objects and inheritance rarely survives the next requirement. Experts reuse arrangements of collaborating objects, and this book writes those arrangements down. A pattern has four parts. The name is a handle so a team can discuss the design in a few words. The problem says when it applies, including the inflexible structure that is the symptom. The solution names roles and collaborations, not one concrete design, because the same idea is applied differently each time. The consequences are the costs and benefits: time, space, and what you can change without redesigning everything else. Skipping that last part is how a pattern becomes a slogan. Two habits run through the catalog. Program to an interface, not an implementation, so clients depend on the requests an object accepts. Favor composition over inheritance: inheritance is white-box reuse fixed at compile time, while composition is black-box reuse that can be swapped at run time. They are sorted by purpose, creational, structural, or behavioral, and by scope, inheritance versus composition. A linked list is too small to be one, and an application framework is too big. Do not apply them indiscriminately. The usual price is an extra indirection, which complicates the design and can cost performance. Read Applicability and Consequences before committing.

### Ch 2 — A Case Study: Designing a Document Editor

Chapter 2 designs Lexi, a WYSIWYG editor, so the patterns are discovered from forces rather than installed from a list. The document is a recursive mix of characters, graphics, rows, and columns. A Glyph hierarchy uses Composite so drawing, measuring, and hit-testing work the same way on a leaf and on a group. Line-breaking policy is a Strategy, so the glyph tree is not welded to one formatter. Scroll bars, borders, and shadows are Decorators, added and removed without a subclass per combination. More than one look-and-feel is an Abstract Factory: one concrete factory builds a consistent family of widgets. More than one window system, without binding Window permanently to a platform, is a Bridge. Menu and button actions that must be queued and undone without the widget knowing the operation are Commands. Walking the structure without exposing its representation is Iterator. Spelling and hyphenation, new analyses over a glyph tree that should stay stable, are Visitors. A student should be able to point at each Lexi problem and name the force the pattern isolates. The lesson is that mapping, not the diagram.

### Ch 3 — Creational Patterns

Creational patterns abstract instantiation so the rest of the system can depend on interfaces. A class creational pattern uses inheritance to vary which class is built. An object creational pattern delegates that choice to another object. They matter more as a design moves from hard-coded behavior toward small behaviors composed together, because creating the right combination is no longer a single constructor call. Two themes recur. Each pattern encapsulates knowledge of which concrete classes the system uses, and each hides how those instances are created and assembled. What the system at large knows is the interfaces. That buys flexibility in what is created, who creates it, how, and when, with the configuration either fixed at compile time or chosen at run time. The five are sometimes competitors and sometimes complementary. Prototype and Abstract Factory can both supply a family of products. A builder can use another creational pattern to decide which parts to build. The chapter illustrates all five on one maze of rooms, walls, and doors, changing only how the maze is constructed. The failure mode is a creational object that merely renames `new` and still leaks the concrete type to every client.

### Abstract Factory

The problem is a product family that must stay consistent. A Motif scroll bar should not be paired with a Presentation Manager button, and clients should not hard-code either class. An abstract factory declares a creation operation per product role. One concrete factory builds the whole family. Clients see only abstract products, so the one place that chooses the concrete factory chooses the look and feel. A new kind of product changes that interface and every concrete factory. Use it when the family is what varies.

### Builder

The problem is a complex object built in steps, with more than one representation. An RTF reader should emit plain text, TeX, or a widget without the parser knowing those products. A director runs the steps against a builder interface. Each concrete builder accumulates a different result and hands it over at the end. A new format is a new builder. Unlike a factory method, which returns a finished object in one call, the client controls the steps. The cost is another hierarchy. Use it when the assembly is stable and the representation is not.

### Factory Method

The problem is a class that must create an object whose concrete type it cannot name. A framework knows when to open a document. Only the drawing application knows that the document is a drawing. The creator declares a method returning the product interface, and subclasses override it. The rest of the creator codes to that interface. The liability is that choosing a product often means subclassing the creator, which is fine when you were going to subclass it and annoying when you were not. The same hook connects parallel hierarchies, such as a figure and the tool that creates it.

### Prototype

The problem is a set of products unknown at compile time, or a factory hierarchy that would only mirror the product hierarchy. A music editor should stamp out notes by copying a prototypical glyph, then adjusting state that should differ. A new kind is another prototype installed at run time, so the client never names the concrete class and there is no parallel factory tree. The obligation is a correct copy. A shallow clone that still shares the prototype's mutable parts corrupts later edits. Prefer this when instances are heavily configured and cheaper to clone than to rebuild.

### Singleton

The problem is a class that must have exactly one instance and a known way to reach it, such as one file system or one window manager. A global variable is reachable and does not stop a second instance. The class hides construction and returns the sole instance from a class operation. A subclass can still be installed so that single instance is a refined type chosen at startup. The consequence not to skip is the access point. Every client that calls it is coupled to that global lifetime. Use it for a real uniqueness invariant, not for convenient shared mutable data.

### Ch 4 — Structural Patterns

Structural patterns compose classes or objects into larger structures. The class-scoped Adapter uses inheritance to reconcile two interfaces. The object-scoped patterns assemble objects at run time. Three diagrams all forward and are easy to confuse. Composite groups same-typed parts into trees. Decorator adds a responsibility to one object at a time. Proxy stands in for a single subject so access can be controlled. Adapter and Bridge are the other pair. Adapter makes an existing interface usable by a client that already speaks a different one, often after the mismatch exists. Bridge splits an abstraction you own from its implementation so both can vary, and you usually design that split in rather than patch it on. The shared cost is another object and another hop. The shared failure is using the hop when nothing on either side actually varies.

### Adapter

The problem is a useful class whose interface is not the one the client already calls. A drawing editor speaks Shape, and a text toolkit does not. Adapter converts one interface into the other. A class adapter subclasses both sides, so it can override adaptee behavior, but it adapts one concrete class and needs multiple inheritance. An object adapter holds the adaptee and forwards, so one adapter covers the adaptee's subclasses. Use it for a mismatch you do not control. If you may change both sides, you do not need it.

### Bridge

The problem is an abstraction with several implementations. Subclassing Window once for X and once for Presentation Manager freezes a platform onto a window kind, and clients recompile when the platform class changes. Bridge puts abstraction and implementor in separate hierarchies. The abstraction holds an implementor and forwards. Either side can grow, and the implementor can be swapped at run time, so a library can change an implementation without forcing clients to recompile. The cost is two hierarchies and a permanent extra hop. Use it when both sides will vary.

### Composite

The problem is a part-whole hierarchy that clients treat uniformly. Users group shapes, then group those groups, and drawing should not care which it holds. A component declares the shared operations. Leaves implement them. Composites store children and forward. Clients stop switching on "is this a group?" The liability is that uniformity. Nothing in the type stops a bad child, so the check is at run time, and an operation that fits only a leaf sits awkwardly on the shared interface. Use it when the recursion is real.

### Decorator

The problem is adding a responsibility to one object and stacking those additions without a subclass per combination. A border on every text view is the wrong granularity. A decorator implements the component interface, holds a component, and does something before or after forwarding. Clients cannot tell the wrapper is there. The same decorator can be stacked twice, which inheritance cannot do cleanly. The cost is a chain of little objects, so identity and debugging get harder. Use it when the additions are optional. A different interface is a different pattern.

### Facade

The problem is a subsystem most clients should not have to learn. A compiler has a scanner, a parser, and a code generator, and a typical client only wants to compile a string. A facade offers a few high-level operations and forwards inward, so internals can change with less recompilation. It does not seal the subsystem. A client that needs a special parse can still use the inner classes. The failure mode is a facade that grows a method per caller until it is a second API. Use it to define an entry, not to forbid experts from crossing it.

### Flyweight

The problem is a huge number of tiny objects, one per character, where an object per use exhausts memory. Flyweight shares them. Intrinsic state, the same across uses, lives in the shared object. Extrinsic state, such as position or the parent glyph, is passed in when the operation runs. A factory usually pools the shared instances. The costs are the time spent passing that context, and the loss of identity: two conceptual characters can be the same object. A shared leaf cannot store a parent pointer. The parent is handed in.

### Proxy

The problem is controlling access to an object without making every client implement the policy. A virtual proxy creates an expensive image only when it is drawn. A remote proxy stands in for an object in another address space. A protection proxy checks rights. A smart reference does housekeeping such as copy-on-write. The proxy implements the subject's interface and forwards after its own job, so the client is unchanged. Hiding a remote object behind a local interface is useful, and dangerous if callers forget latency and failure. Adding visible behavior, rather than controlling access, is Decorator instead.

### Ch 5 — Behavioral Patterns

Behavioral patterns distribute responsibility and communication. The class-scoped ones, Template Method and Interpreter, use inheritance to fix the skeleton of an algorithm or a grammar. The object-scoped ones wire collaborators that can be rearranged at run time. Two pairs are the usual traps. State and Strategy share a structure, a context delegating to a family of objects, but a strategy is an algorithm the client usually chooses, while a state is the object's mode and the transitions belong to its lifecycle. Template Method and Strategy both vary a step of an algorithm. The first binds the variant by subclassing. The second binds it by delegation, so it can be swapped per instance. The shared failure is the extra object when the behavior does not actually vary, and the missing object when a conditional has already been copied into every caller.

### Chain of Responsibility

The problem is a request more than one object might handle, where the sender should not know which, and the candidates can change. Context-sensitive help is the example: the button, else the dialog, else something more general. Handlers share a type and a successor. Each handles the request or forwards it, and the chain can be rebuilt at run time. Receipt is not guaranteed. The request can fall off the end, and the compiler will not say so. If one known object should always answer, call it directly.

### Command

The problem is issuing a request without knowing the operation or the receiver, and still queuing, logging, or undoing it. A toolkit button cannot hard-code the application's action. Command turns the request into an object with Execute. A concrete command binds a receiver. The invoker stores commands and calls Execute. A macro is a Composite of commands. Undo is state the command knows how to reverse, often with a Memento. The cost is a class per action, too much machinery for a one-line call that never travels. Use it when the request must wait or be reversed.

### Interpreter

The problem is a small language the program must evaluate. Each grammar rule becomes a class, a sentence is a tree of those classes, and interpret on a node recurses through its children. Extending the grammar is a new class. The book's warning is the liability. A class per rule is hard to maintain once the grammar is large, and a parser generator is then the better tool. Use it for a modest domain language, not as a compiler architecture.

### Iterator

The problem is walking an aggregate without exposing whether it is a list or a tree, and without freezing one order into the aggregate's interface. An iterator holds the cursor and offers a small protocol. The aggregate creates iterators, so two traversals can be in progress at once, and a different subclass can walk in a different order. The contract to name is mutation. If the aggregate changes under a live iterator, someone must define whether that iterator is robust or fails. A language that already ships this has not retired the idea.

### Mediator

The problem is colleagues in a many-to-many tangle. Dialog widgets that enable and fill one another each hold the others, so a new widget changes all of them. A mediator encapsulates the protocol. Colleagues talk to it, not to each other, and a protocol change often subclasses only the mediator. The liability is the center. The mediator can absorb so much behavior that it is harder to maintain than any colleague was. Use it when the protocol is what changes. Two objects that simply need each other do not need one.

### Memento

The problem is snapshotting internal state for later restore without publishing it. A constraint solver's undo cannot store only "the user moved this," because the hidden equations must roll back and must not become public. The originator creates a memento. A caretaker, such as the history, can hold it and hand it back, and cannot inspect it. The cost is copying. Large or frequent snapshots are expensive. If the client is already allowed to see the state, a plain copy is enough.

### Observer

The problem is several objects that must stay consistent with one subject, without the subject knowing their classes. One timer can drive a digital clock and an analog clock. The subject keeps a list and notifies it. Observers register and drop off. The subject knows only a small update interface, so a new display attaches without editing the timer. Observers do not see each other's cost, so one change can cascade. Push sends details the subject assumes they want, which hurts reuse. Pull sends almost nothing, and each observer asks what changed. Deleting the subject must not leave a dangling reference.

### State

The problem is behavior that changes with mode, otherwise a status flag and scattered conditionals. A connection that is listening, established, or closed accepts different operations in each mode. Each mode is an object with one interface. The context delegates to the current state and changes behavior by replacing it, so a new mode is a new class. Someone must own the transitions. If a state chooses its successor, it knows at least one other state. More classes are a bad trade when one conditional was clearer.

### Strategy

The problem is a family of algorithms the client should swap, including at run time, without a subclass of the client per variant. Line breaking in Lexi changes. The glyph structure does not. The context holds a strategy and delegates the varying step, which is the composition alternative to freezing the algorithm into a subclass. Someone must know enough to pick the strategy. Data the algorithm needs either widens its interface or couples it back to the context, and each strategy is another object. If only tiny hooks change inside a stable skeleton, Template Method is less machinery.

### Template Method

The problem is classes that share an algorithm's shape and differ in steps. Copying the whole algorithm into each subclass drifts. The base class implements the skeleton and calls primitive operations and hooks that subclasses override. Control is inverted: the parent calls the child, which the book, citing Hollywood, names don't call us, we'll call you. A subclass can vary only the steps the template exposes, and it cannot swap that variant at run time the way a Strategy can. Use it when the skeleton is stable and inheritance is an acceptable bond.

### Visitor

The problem is a new operation over a stable structure, such as spelling or hyphenation over Lexi's glyphs, without a new method on every element. Each element accepts a visitor and calls back the visit method for its own type. That double dispatch picks both the operation and the element. A new analysis is a new visitor. Adding an element type is the expensive direction, because every visitor must learn it, and the visitor often needs internals, so encapsulation thins. Use it when the structure sits still and the operations change. A language with multi-methods needs this less.
