---
title: Effective Java (3rd ed.)
author: Joshua Bloch
year: 2018
category: Language-Specific
focus: Idiomatic Java; principles transfer to all OO languages
---

# Effective Java (3rd ed.) — Joshua Bloch (2018)

Local copy: none. This note is from public chapter guides, not a local book.

The third edition is ninety items in twelve chapters, updated for the libraries and language changes through Java 9, including lambdas and streams. An item is a constraint on the next public type you ship. The teaching core below is every item, not a sample. Principles such as accessibility, immutability, composition, and "measure before you optimize" transfer to other languages. The Java-specific mechanism under each one does not.

## Chapter notes

### Ch 1 — Introduction

Java accumulated ways to do the same job. Generics did not remove raw types. Try-with-resources did not remove finalizers. Lambdas did not remove anonymous classes. The platform still runs code written in the older style, and that code still compiles beside the newer style. The difficulty is no longer "can I make this method return." It is which of the legal designs other code is allowed to depend on. This edition collects ninety short items, written by one of the designers of the collections framework, grouped by the kind of decision: construction, the methods every object inherits, types, generics, enums, functions, methods, everyday programming, exceptions, concurrency, and serialization. Students treat the list as a style guide of banned syntax. An item is a rule about a contract. The consequence of copying a snippet and skipping the item is an API you cannot change, because callers already depend on the accident. Read each item as a check on the next type you publish. Later items often exist because the obvious earlier technique becomes unsafe once the code is no longer private.

### Ch 2 — Creating and Destroying Objects

#### Item 1 — Consider static factory methods instead of constructors

A constructor cannot have a name other than the class, and it always returns a new instance of that exact class. A static factory can be named for the kind of instance it returns, can return a subtype or a cached value, and can refuse to construct. Students hear "factory" and build a factory class hierarchy. This item is one method on the type, not the Gang of Four pattern. The consequence of constructors only is that two ways to build the same type look identical at the call site, and every call allocates even when a cached instance would be the correct result.

#### Item 2 — Consider a builder when faced with many constructor parameters

A long constructor forces callers to pass values positionally, and telescoping overloads force a new overload for each optional parameter. A builder collects named settings and produces the object in one step, which is how a class with many optional fields stays readable. Students reach for a JavaBean, a no-arg constructor plus setters, which leaves the object half-initialized and mutable. The mix-up is between a mutable bag of fields and a construction process that ends in one finished value. The consequence of the bean is a published object that other threads can see before its required fields exist.

#### Item 3 — Enforce the singleton property with a private constructor or an enum type

A type with a public constructor is not a singleton, no matter what the comment says. A private constructor plus one static instance can do it, and an enum with a single constant can do it with less machinery, including safer serialization. Students implement the singleton by convention, or they add `readResolve` later and think the constructor is still the control point. The mix-up is between "we only call the constructor once" and a type the language will not instantiate twice. The consequence of the convention is a second instance from reflection, cloning, or a deserialized byte stream.

#### Item 4 — Enforce noninstantiability with a private constructor

A utility class of static methods still has a default public constructor unless you suppress it. Callers can new it up, and tools will suggest they do. A private constructor, with a comment that the class is not for instantiation, closes that. Students use an abstract class so "nobody can construct it." An abstract class is an invitation to subclass, which is a different decision. The mix-up is between "no instances" and "please extend me." The consequence of the abstract utility is a subclass that exists only to call static methods through an instance, and a type hierarchy you never meant to support.

#### Item 5 — Prefer dependency injection to hardwiring resources

A class that constructs its own collaborator, or reaches for a static singleton, hides the resource it depends on and makes a test supply a fake only by breaking the class. Pass the resource in. The constructor or the method states the dependency, and the caller chooses the implementation. Students treat this as a framework requirement and add a container before they add a parameter. The mix-up is between a particular injector product and the practice of not new-ing your dependencies inside the type that uses them. The consequence of the hardwired resource is a class that can talk to only one database, one clock, or one production client.

#### Item 6 — Avoid creating unnecessary objects

Allocation is cheap until it is on a hot path, and some objects are expensive for reasons other than the allocator. A regex compiled on every call, a new `String` wrapped around a literal, and autoboxing inside a tight loop all create objects the method did not need. Reuse an immutable value when the reuse is still correct. Students cache everything, including a mutable object that the next caller will modify. The mix-up is between avoiding waste and sharing a value that is not safe to share. The consequence of the needless object is time and garbage on the path you actually measure. The consequence of caching a mutable object is a bug that looks like a race.

#### Item 7 — Eliminate obsolete object references

A collection, an array slot, or a cache that still points at an object the program is "done with" keeps that object alive. Garbage collection cannot see that your stack's logical size is smaller than its array. Null out the slot when you pop, and do not let a cache grow without eviction. Students hear "memory leak" and look only for native allocations. The mix-up is between a reachable reference you forgot and a collector bug. The consequence is a process whose heap grows with the high-water mark of a data structure that looks empty to the rest of the program.

#### Item 8 — Avoid finalizers and cleaners

A finalizer or a cleaner runs, if it runs, at a time the collector chooses. It is not a destructor, it can resurrect an object, and it can delay reclamation for a long time. Close resources explicitly. Students use a finalizer as a backstop for a file or a lock they might forget, and then write code that assumes the backstop is prompt. The mix-up is between a hint to the collector and a lifecycle you control. The consequence is a file descriptor exhausted while the finalizer queue is still long, or a security check that an attacker postpones by keeping the object barely alive.

#### Item 9 — Prefer try-with-resources to try-finally

Resources that implement `AutoCloseable` should be opened in a try-with-resources header so they close even when the body throws. A finally block that closes two resources can throw from the close and hide the original exception. Students keep a handwritten finally because they learned it first, and they close in the wrong order or swallow the close failure. The mix-up is between "I have a finally" and "both the body and the close can fail, and I kept the interesting failure." The consequence of the manual version is a leaked resource or an exception that reports the close and loses the bug.

### Ch 3 — Methods Common to All Objects

#### Item 10 — Obey the general contract when overriding equals

The default `equals` is identity. Override it when two distinct objects can be interchangeable values, and then obey reflexivity, symmetry, transitivity, consistency, and "not equal to null." Inheritance is where this breaks: a subclass that adds a field and compares it will not be symmetric with the parent. Students override `equals` to compare one convenient field, or they use `==` on strings because it passed a test that interned them. The mix-up is between identity and value equality. The consequence of a broken contract is a collection that loses entries or contains the same value twice, because `HashMap` and the language believe the contract even when your method does not.

#### Item 11 — Always override hashCode when you override equals

Equal objects must have the same hash code. The platform uses the hash to choose a bucket and `equals` to confirm. If you change equality and leave the identity hash, two values that compare equal land in different buckets and the lookup fails. Students assume the compiler pairs the two methods, or they return a constant hash, which is legal and turns the map into a list. The mix-up is between a hash that is merely valid and a hash that still distinguishes unequal objects. The consequence of the forgotten override is a set that claims not to contain a value you just added. Include the same fields in both methods.

#### Item 12 — Always override toString

`Object.toString` prints the class name and the identity hash, which is useless in a log and actively misleading in a bug report. A value type should say its state in a form a human can read. Specify whether the format is a committed contract or only a diagnostic. Students either skip it, or they parse the diagnostic string in another service. The mix-up is between a debugging aid and a serialization format. The consequence of the default string is an incident timeline full of `Foo@1a2b3c`. The consequence of parsing it is a client that breaks when you add a field to the message.

#### Item 13 — Override clone judiciously

`Cloneable` is a marker with a strange contract: `clone` is on `Object`, it is not public there, and it copies fields without calling a constructor. A correct clone is hard once the object holds mutable structures, because a shallow copy shares them. A copy constructor or a copy factory is usually clearer. Students call `clone` and assume they got a deep, independent value. The mix-up is between a new identity and a new deep state. The consequence of the shallow clone is two objects whose later mutations corrupt each other, plus a type that is painful to make final or generic.

#### Item 14 — Consider implementing Comparable

`Comparable` defines the type's natural order, which sorted collections and tree maps will use without a separate comparator. The contract has to agree with `equals` when you can manage it: if `compareTo` says two objects are tied, `equals` should too, or a tree set will disagree with a hash set about membership. Students order on one field for a single screen and publish that as the natural order. The mix-up is between a sort for one call site and an order every sorted collection will assume. The consequence of an order that disagrees with `equals` is a set that drops an element `equals` would have kept.

### Ch 4 — Classes and Interfaces

#### Item 15 — Minimize the accessibility of classes and members

Every public member is a promise. Package-private is the default for a reason: it is visible to the package that must see it and hidden from the rest of the world. Private is for the implementation of one class. Protected is public to every future subclass, including subclasses you do not control. Students make a field public to avoid a getter, or they make a class public because a test in another package needed it. The mix-up is between "the compiler stopped me" and "a caller now depends on this." The consequence of the wide opening is that you cannot change a representation, because unknown code reads the field or calls the helper.

#### Item 16 — In public classes, use accessor methods, not public fields

A public field is a contract that the field exists, is mutable or not exactly as declared, and will keep its type. An accessor lets you change the representation, add a check, or return a defensive copy later. For a public class, that flexibility is the point. A package-private class can be more direct because you can change every caller. Students apply the item as "never use a field" inside a private nest, or they expose public fields on a type that has already escaped the package. The mix-up is between an internal record and a published type. The consequence of the public field is a caller that writes values you cannot validate.

#### Item 17 — Minimize mutability

An immutable object has one state, forever. That makes it shareable, cacheable as a map key, and safe to publish without synchronization. Prefer final fields, no setters, and methods that return a new value instead of changing this one. Students hear immutable and copy defensively on every call even for a value that never escapes, or they leave one field mutable "for convenience" and still call the object immutable. The mix-up is between an object that is expensive to update and an object whose state can change under a caller who aliased it. The consequence of the hidden mutable field is a key whose hash changes while it sits in a map.

#### Item 18 — Favor composition over inheritance

Subclassing inherits implementation, not just a type. If you override a method, you depend on which other methods of the superclass call the one you overrode, and those self-calls are usually undocumented. Composition wraps the existing type, implements the behavior you want, and forwards. Students extend a concrete class to reuse ten lines. The mix-up is between "is a kind of" in the domain and "inherits this code." The consequence of the subclass is a break on the next library release that calls your override from a method that did not used to, or a fragile base class your own team can no longer edit.

#### Item 19 — Design and document for inheritance or else prohibit it

If a class is not final and not documented for subclassing, someone will subclass it anyway and depend on your private call pattern. Either design for that, document which methods call which overridable methods, and test a subclass, or prohibit inheritance with final or a private constructor plus static factories. Students leave classes open because "someone might want to extend this." The mix-up is between a hook you support and an accident of non-final. The consequence of the accidental opening is a subclass that breaks when you inline a method, which you were entitled to do only if inheritance was forbidden.

#### Item 20 — Prefer interfaces to abstract classes

An interface is a type a class can add without spending its one superclass. An abstract class forces that slot and pushes implementation on every subclass. Default methods let an interface carry behavior, with limits: no state, and no way to reach fields of the implementor except through other interface methods. Students start with an abstract class so they can share a field. The mix-up is between a shared type and a shared superclass. The consequence of the abstract base is a hierarchy that cannot also extend the domain base it actually needed. Put the type in the interface. Share code with a skeletal implementation that implementors can choose to extend, or with composition.

#### Item 21 — Design interfaces for posterity

Once an interface is public, adding a method used to break every implementor. Default methods make addition possible and do not make it safe. A default can conflict with another interface's default, and it can be wrong for an implementor who had a legitimate reason not to have that method. Students add default methods as casually as they add a concrete helper. The mix-up is between source compatibility and a behavior every existing implementation just inherited. The consequence is a class that compiles, runs the new default, and violates an invariant the original author was maintaining by not having the method. Design the interface as if you will not get to change it.

#### Item 22 — Use interfaces only to define types

An interface is a type callers implement or pass. It is not a bag of constants. A constant interface forces those constants into the public API of every implementor, including implementors that do not care, and it keeps the constants in the binary contract. Use a class or an enum for the constants. Students implement a constants interface to get the names into scope without qualification. The mix-up is between a namespace trick and a type. The consequence is an API that re-exports another team's constants and cannot stop, because clients implemented the interface to see the names.

#### Item 23 — Prefer class hierarchies to tagged classes

A class with a `kind` tag and then fields that only apply to one kind is several types trapped in one. Switch statements forget a case. The unused fields are still there. A hierarchy, or a sealed set of types, gives each kind its own fields and lets the compiler notice a missing case more often. Students keep the tag because one class is "simpler to serialize." The mix-up is between one source file and one concept. The consequence of the tagged class is a method that reads `radius` on a rectangle because a new tag forgot to update the switch. Split the types when their data and behavior already differ.

#### Item 24 — Favor static member classes over nonstatic

A nonstatic member class holds a hidden reference to the enclosing instance. That is what you want for an iterator that must see the outer collection. It is a leak when the nested class is stored in a cache or a long-lived listener and keeps the outer object alive. A static member class does not have that reference unless you pass one. Students nest a helper "because it is only used here" and leave it inner by default. The mix-up is between nesting for namespace and capturing the outer instance. The consequence is a memory leak that a heap dump shows as your helper, not as the huge outer object it pinned.

#### Item 25 — Limit source files to a single top-level class

Two top-level classes in one file compile, and the file name will not match both. Tools, static imports, and humans then look in the wrong place. One top-level type per file is the rule that keeps the public shape of the package discoverable. Students colocate a small helper in the same file as a shortcut and then add a second public class. The mix-up is between a nested helper, which is fine, and a second top-level citizen hiding in someone else's file. The consequence is a class that reviewers cannot find, and a build that depends on compilation order in ways you will not reproduce locally.

### Ch 5 — Generics

#### Item 26 — Don't use raw types

A raw `List` is a generic type with the type argument thrown away. The compiler will let you put a `URL` in a list of strings, and the failure moves to a cast far from the bug. Generics exist so that this class of bug is a compile error. A raw type is not the same as `List<Object>`, which is honest about mixed contents, or a wildcard, which is honest about "some type I do not know." Students silence the warning with a raw declaration because a legacy API returned one. The mix-up is between interoperating with old code at the boundary and letting the raw type spread. The consequence is a `ClassCastException` in a caller that never cast, because the heap was polluted earlier.

#### Item 27 — Eliminate unchecked warnings

An unchecked warning is the compiler saying the generic guarantee now depends on you. Each one should be removed by fixing the type, or isolated and suppressed with a comment that says why the operation is actually safe. A blanket suppression on a whole class hides the next real mistake. Students suppress at the class level to get a clean build. The mix-up is between a quiet compiler and a checked proof. The consequence of the blanket annotation is a raw-type bug that no longer has a warning at the only line that could have caught it. Make the suppression as small as the line that is genuinely safe.

#### Item 28 — Prefer lists to arrays

Arrays are covariant and reified. A `String[]` is a subtype of `Object[]`, and the store check happens at runtime. Generics are invariant and erased, so a `List<String>` is not a `List<Object>`, and the check happens at compile time. Mixing them, an array of a generic type, produces warnings and can produce heap pollution. Students pick arrays because they are faster and familiar. The mix-up is between a storage optimization and a type system that cannot see the array store. The consequence is a runtime `ArrayStoreException`, or a design that cannot express the element type you meant. Use a list unless you have measured a real need for the array.

#### Item 29 — Favor generic types

A container written against `Object` forces every caller to cast, and the casts are where the lies enter. Make the class generic in its element type so the cast happens once, inside, at the boundary with an array or a legacy API. Students leave the class raw-friendly "so old callers still compile" and never finish the conversion. The mix-up is between a migration step and the type you publish. The consequence of the `Object` container is that every client repeats a cast the class could have done once, and one client casts to the wrong type. Prefer a generic type even when the implementation still hides one unchecked conversion.

#### Item 30 — Favor generic methods

A method that takes and returns `Object` has the same problem as a type that does. Make the method generic so the relationship between arguments and the result is visible: the thing you passed is the kind of thing you get back. Type inference usually means the caller does not write the type argument. Students copy the method once per concrete type instead. The mix-up is between a generic method and a family of overloads. The consequence of the copies is that a new element type needs another overload, and the `Object` version cannot stop a caller from mixing two elements that must be the same type.

#### Item 31 — Use bounded wildcards to increase API flexibility

`List<String>` is not a `List<Object>`. Without wildcards, a method that only reads cannot accept a list of a subtype, and a method that only writes cannot accept a list of a supertype. PECS is the rule: producer-extends, consumer-super. A source of values uses `? extends T`. A destination uses `? super T`. Students put the wildcard on every parameter, including one the method both reads and writes. The mix-up is between maximum question marks and the direction data flows. The consequence of the wrong bound is an API that either will not compile for legitimate callers or will not let you get a `T` back out. Use an exact type parameter when the method does both.

#### Item 32 — Combine generics and varargs judiciously

A generic varargs method creates an array of a non-reifiable type. The array's runtime component type is weaker than the source type, so a method that stores that array where callers can later write the wrong element pollutes the heap. The compiler warns because it cannot prove you did not leak the array. `@SafeVarargs` is for the author who has proved the method does not expose the array, not for the caller, and not for a method that is overridable. Students stamp `@SafeVarargs` on every warning. The mix-up is between a method that only reads its varargs and a method that publishes the array. The consequence of the leak is a `ClassCastException` at a get, not at the bad write. Do not expose a generic varargs array.

#### Item 33 — Consider typesafe heterogeneous containers

Sometimes the key is a type: one map from `Class<T>` to a value of that `T`, so a client can store a `String` and an `Integer` without casts at the call site. The container checks, with `Class.cast`, that the value matches the key. That is a heterogeneous container, and it is typesafe only if every put goes through the check. Students use `Map<Class<?>, Object>` and cast on the way out at every call. The mix-up is between a map the container polices and a map each caller polices. The consequence of the unpoliced map is a value stored under the wrong class literal, which fails far from the put. Favor this pattern when the set of types is open and each type appears once.

### Ch 6 — Enums and Annotations

#### Item 34 — Use enums instead of int constants

An `int` constant has no type. Any int will do, the names live in the constant's class rather than in a real type, and a printed value is a bare number. An enum gives you a closed set of instances, a place for behavior, and a compiler that will not accept a random integer. Students keep the ints because they match a database column, or they use an enum and then switch on it in every caller instead of putting the behavior on the constant. The mix-up is between a named number and a type. The consequence of the int is a silent invalid value, and a switch that cannot tell two different constant classes apart when their numbers collide.

#### Item 35 — Use instance fields instead of ordinals

`ordinal()` is the position of a constant in the source file. It changes when someone reorders the constants. Deriving a business value, a code stored in a database, from that position couples your data to source layout. Store the value in an instance field set by the enum's constructor. Students use `ordinal()` because it is already there and dense. The mix-up is between a compiler detail and a domain code. The consequence is a stored 2 that meant `BLUE` until someone inserted a constant above it, after which every old row is a different color.

#### Item 36 — Use EnumSet instead of bit fields

A bit field packs flags into an int. Callers pass the wrong combination, you cannot iterate the set cleanly, and the type of the parameter is still `int`. `EnumSet` is a set of enum constants, implemented compactly, with the type system checking each element. Students keep the bit mask because it looks like the C they learned, or because a prototype stored one integer. The mix-up is between a compact encoding and an API. The consequence of the mask is a caller that ors together flags from two different enums and a method that cannot reject it. Take a `Set<Flag>` at the boundary even if you pack bits behind it.

#### Item 37 — Use EnumMap instead of ordinal indexing

An array indexed by `ordinal()` is another hidden dependence on declaration order, and it has no key type. An `EnumMap` is a map whose keys are the enum, with array-like cost and a real type. Students allocate `Thing[] values = new Thing[Kind.values().length]` and index by ordinal. The mix-up is between a fast table and a table the type system can see. The consequence of the ordinal index is an `ArrayIndexOutOfBoundsException` after a constant is added in a file the array's owner did not rebuild in their head, or a silent association with the wrong constant. Use `EnumMap` unless you have a measured reason not to.

#### Item 38 — Emulate extensible enums with interfaces

A true enum cannot be extended in another file. When a library needs a fixed set and an application needs to add its own values, an interface that the enum implements lets clients pass either the library's constants or their own implementation. The trade is real: you lose some of the closed-world switch checking on the interface. Students make the enum itself pretend to be open by reserving an `OTHER` constant. The mix-up is between a closed set and a set a downstream team must extend. The consequence of `OTHER` is a second channel, usually a string, that carries the actual kind with none of the type safety. If extension is required, put the contract on an interface.

#### Item 39 — Prefer annotations to naming patterns

JUnit once treated a method whose name started with `test` as a test. Spelling mistakes were skipped silently. An annotation is a typed marker the tool can see, with elements for the configuration that used to hide in the name. Students invent a new naming rule for a framework because reflection can list methods. The mix-up is between a convention a human might follow and a declaration the compiler or the tool can check. The consequence of the naming pattern is a test that does not run, a serializer that skips a field, or a security check that does not fire, all with a green build. Prefer an annotation when a tool must find the element reliably.

#### Item 40 — Consistently use the Override annotation

`@Override` asks the compiler to prove the method actually overrides or implements a method you meant. Without it, a misspelled method, or a method whose parent signature changed, is a new method that happens to sit nearby. The bug is quiet. Equals that does not override `equals` is the famous case: your "equality" is never called. Students add the annotation only when an IDE inserts it. The mix-up is between a comment to reviewers and a check. The consequence of the missing annotation is a method that looks like it customizes a superclass and does not. Put `@Override` on every method that you believe overrides something.

#### Item 41 — Use marker interfaces to define types

A marker interface, with no methods, still creates a type. You can say `List<MyMarker>` and the compiler will reject a class that does not implement it. A marker annotation carries data for tools but does not give you that type. Use the interface when you need to restrict a type parameter or a variable. Use the annotation when the fact is only for a processor or a runtime lookup that cannot be expressed as a type. Students mark classes with annotations and then cast. The mix-up is between metadata and a type constraint. The consequence of the annotation-only marker is a failure at runtime, in a tool, instead of at the call that passed the wrong class.

### Ch 7 — Lambdas and Streams

#### Item 42 — Prefer lambdas to anonymous classes

An anonymous class is a type you invented to pass one behavior. A lambda is the behavior without the type noise, and it is what modern APIs expect for a functional interface. Lambdas do not get their own `this`, and they cannot implement two methods. Students convert every anonymous class, including ones that are not functional interfaces, or they use a lambda so long that it hides control flow. The mix-up is between a short function and a class that happened to be written inline. The consequence of the huge lambda is a stack trace and a review that cannot see the branches. Use a lambda when the anonymous class was only a single-method behavior. Keep a class when you need state, a name, or more than one method.

#### Item 43 — Prefer method references to lambdas

A method reference names an existing method instead of wrapping it in a lambda that only calls it. The reference is shorter and, when the name is good, clearer. It is not clearer when the name is `apply` or when the lambda does anything besides the forward. Students convert every lambda into a reference, including one whose lambda made the argument mapping obvious, or they refuse references because they look like new syntax. The mix-up is between brevity and a name that carries the meaning. The consequence of a reflexive conversion is `Thing::thing` noise, or a lambda that obscures the fact that you are passing an existing function. Prefer the reference when it reads as the operation.

#### Item 44 — Favor the use of standard functional interfaces

`java.util.function` already has types for a value in and a value out, a predicate, a consumer, a supplier, and primitive specializations that avoid boxing. Reusing them lets your method accept every lambda and method reference callers already know. A custom interface is justified when the standard name would lie, when you need two methods, or when a domain name is the documentation. Students declare `interface Handler { void go(String s); }` for a single method. The mix-up is between a domain type and a function shape that already exists. The consequence of the custom shape is a lambda that does not compose with the JDK methods your callers want to use. Use the standard interface unless a better name teaches something the standard name cannot.

#### Item 45 — Use streams judiciously

A stream expresses a pipeline of transformations over a sequence. It is excellent when the problem is "map, filter, collect" and the intermediate steps have names a reader can hold. It is a poor default for a loop with several local variables, early exits that mean different things, or a body a debugger must step through statement by statement. Students rewrite every loop as a stream, or they refuse streams and keep a copy-paste loop the library already expresses. The mix-up is between a pipeline and control flow. The consequence of the forced stream is a chain of side effects and nested optionals that is longer and harder to fix than the loop it replaced. Use the form that a reader can check.

#### Item 46 — Prefer side-effect-free functions in streams

Stream operations are assumed to be functions of their input. A lambda that increments a counter outside the pipeline, or that adds into an external list, depends on the stream running sequentially and exactly once. Parallelism and future library changes break that assumption. `forEach` that mutates is usually a loop that should have stayed a loop. Students use the stream as a foreach with different punctuation. The mix-up is between a pipeline that produces a value and a disguised loop that mutates one. The consequence is a count that is wrong under parallel execution, or a collector you bypassed so the result is no longer visible in the return value. Keep the function pure and collect at the end.

#### Item 47 — Prefer Collection to Stream as a return type

A `Collection` can be iterated more than once, asked for its size, and turned into a stream by the caller. A `Stream` can be consumed once and forces the caller into the pipeline even when they wanted a list they can index. Return a stream when the result is infinite, lazy, or too large to materialize, and say so. Students return `Stream` because the implementation was a pipeline. The mix-up is between an internal technique and the type callers must live with. The consequence of the stream return is a caller who writes `collect` immediately, or who iterates twice and gets an empty second pass. Return the collection unless laziness is the feature.

#### Item 48 — Use caution when making streams parallel

Parallel streams use a shared fork-join pool and pay for splitting and joining. They help on large, CPU-heavy pipelines over data structures that split cheaply, such as arrays and some lists. They hurt on small jobs, on sources that do not split, on blocking work, and on pipelines whose lambdas are not safe to run concurrently. Students add `parallel()` because the machine has many cores. The mix-up is between available hardware and a workload that benefits from that hardware. The consequence is a slower method, a pool starved for the rest of the process, or a race in a lambda that was fine when it was sequential. Measure the parallel version against the sequential one on realistic data before you keep it.

### Ch 8 — Methods

#### Item 49 — Check parameters for validity

A public method should reject a bad argument at the door. If it stores the argument and fails much later, the stack trace points at an innocent caller. State the precondition in the method's contract and check it with a clear exception, typically `IllegalArgumentException` or `NullPointerException`, before you mutate anything. Private methods can rely on a check the public entry already did. Students check nothing and call it "trust the caller," or they check the same condition at every layer and obscure the real failure. The mix-up is between a defensive boundary and a tax on every private helper. The consequence of the missing check is a corrupt object that throws on a later, unrelated call. Fail at the public method that received the bad value.

#### Item 50 — Make defensive copies when needed

A method that stores a mutable object it was given, or returns its internal mutable object, shares state with the caller. The caller can change the value after your check, or can change the value you thought you encapsulated. Copy on the way in, before you validate, and copy on the way out. The copy must be a real copy, not a cast the caller controls. Students wrap the value in `Collections.unmodifiableList` and think they copied it. An unmodifiable view still tracks the original list. The mix-up is between a read-only view and an independent snapshot. The consequence of the shared list is a class invariant that holds only until the caller's next `add`.

#### Item 51 — Design method signatures carefully

Names should say what the method does. Parameter lists should be short enough to remember, in a consistent order across the type, and typed so that a swapped argument is a compile error when you can arrange it. A boolean parameter that switches behavior is often two methods trying to share a name. Students add a flag, then another flag. The mix-up is between one flexible method and two operations. The consequence of the flag list is a call site nobody can read without the declaration, and a combination of flags you do not support but cannot reject. Prefer two methods, or a small parameter object, over a signature that requires a comment at every call.

#### Item 52 — Use overloading judiciously

Overload resolution is static. The compiler picks the method from the compile-time types of the arguments, not from the runtime class of the objects. Two overloads that differ only by related types will surprise a caller who has a `Collection` variable holding a `List`, or a null that could match more than one. Overriding is a different mechanism: the runtime type chooses the implementation of the same signature. Students treat overloading as overriding with extra convenience. The mix-up is between a compile-time choice and a runtime choice. The consequence is a call that runs the wrong body, usually the more general one, with a green build. If the choice would not be obvious at the call, use different method names.

#### Item 53 — Use varargs judiciously

Varargs let a caller pass any number of trailing arguments. The cost is an array allocation, and the ambiguity is whether zero arguments is legal. If the method needs at least one argument, take that argument explicitly and then a varargs tail, so the type system rejects the empty call. Students make every list-like parameter varargs, including one that is usually passed a collection you already have. The mix-up is between a convenient call site for a handful of values and an API that forces an array on a hot path. The consequence is needless allocation, or a method that silently accepts no inputs and then fails inside. Use varargs for the rare trailing list, not as a default.

#### Item 54 — Return empty collections or arrays, not nulls

A method that returns null to mean "none" forces every caller to remember the check. The one caller who forgets throws `NullPointerException` far from the empty case. An empty collection or a zero-length array is a real object that loops and streams already handle. Returning the same empty immutable instance is cheap. Students return null to avoid allocating an empty list, which is a cost they have not measured, or they return null to mean "I failed" when they should have thrown. The mix-up is between absence of elements and absence of an answer. The consequence of null is a defensive check copied at every call site, and a crash at the call site that did not copy it.

#### Item 55 — Return optionals judiciously

`Optional` makes "there may be no value" visible in the type, which is what you want for a return value whose absence is ordinary, not exceptional. It is a poor field, a poor map key, and a poor element type for a collection, and it is unnecessary on a method that always has a value. Optional of a primitive has boxing cousins for a reason. Students wrap every parameter and every field, or they call `get` and reintroduce the crash. The mix-up is between a return type that forces the caller to consider absence and a general-purpose maybe-box. The consequence of `get` is the same null crash with more syntax. Return optional for a computed absence. Do not use it as a field to avoid thinking about construction.

#### Item 56 — Write doc comments for all exposed API elements

A public type, method, and field will be used by someone who cannot ask you what the null means. The doc comment is the contract: what it does, what the parameters must satisfy, what it returns, and what it throws. Implementation comments inside the method do not appear in the API page the caller reads. Students generate a comment that repeats the method name, or they document only the happy path. The mix-up is between a comment that satisfies a coverage tool and a contract that answers the question the caller has. The consequence of the repeated name is an API page with no information, so callers discover the behavior by experiment and then depend on whatever they observed.

### Ch 9 — General Programming

#### Item 57 — Minimize the scope of local variables

A variable declared at the top of a method is visible to code that should not touch it, and it invites reuse for a second purpose. Declare it where you have the value, in the smallest block that needs it. A loop index declared in the `for` header cannot leak into the next loop. Students declare everything first because a course required it, or they reuse `tmp` for two types of fact. The mix-up is between a short method and a short live range. The consequence of the wide scope is a use of a variable before it means anything, or a second meaning that makes the first assignment a lie. Narrow scope is how a reader knows which lines can affect a value.

#### Item 58 — Prefer for-each loops to traditional for loops

A traditional indexed loop can use the wrong bound, the wrong list, or an index from a nested loop. A for-each loop says "each element" and removes that class of bug, for arrays and for collections. It is the wrong tool when you need the index itself, when you must remove elements through an iterator, or when you are walking several sequences in lockstep. Students nest index loops over collections and then mix `i` and `j`. The mix-up is between a loop that needs a position and a loop that needs a value. The consequence of the index, when you did not need it, is an off-by-one that a for-each cannot express. Prefer for-each unless the index is part of the problem.

#### Item 59 — Know and use the libraries

The platform already contains collections, concurrency utilities, math, and time. A hand-rolled loop for a job the library does is code you will debug and callers will not recognize. The standard implementation has usually seen the edge cases you will hit in production, and it is maintained when the JDK is. Students reimplement a join, a shuffle, or a date difference because they can see how to do the simple case. The mix-up is between learning the language syntax and learning the library that is the other half of the language. The consequence of the homemade utility is a subtle bug in a corner the library already specified, plus a review spent on your sort instead of on the feature. Look before you write the helper.

#### Item 60 — Avoid float and double if exact answers are required

`float` and `double` are binary floating-point. They cannot represent most decimal fractions exactly, so a money calculation that looks like tenths of a cent will drift. Equality on the result is the wrong test. For an exact decimal, use `BigDecimal`, or use integers in the smallest unit and scale only at the boundary. Students use `double` because the type is faster and the error is invisible in a short test. The mix-up is between a measurement that tolerates rounding and a quantity that must add up. The consequence is a ledger that does not balance by a fraction of a cent, or a comparison that fails for two values that print the same. Do not store money in a binary float.

#### Item 61 — Prefer primitive types to boxed primitives

A primitive cannot be null and does not allocate. A boxed `Integer` can be null, allocates when you create one, and uses reference equality under `==` once the values leave the small cache. Autoboxing hides the conversion, especially inside `==` and inside loops. Students store every number as `Integer` because a collection required it, and then they use `==` because it worked for small test values. The mix-up is between a number and an object that holds a number. The consequence is a null unbox that throws, a loop that allocates on every increment, or an equality test that fails for 1000 and passes for 3. Use the primitive unless you are at a generic boundary that demands an object.

#### Item 62 — Avoid strings where other types are more appropriate

A string is a fine way to show text and a poor way to be an enum, a number, a composite key, or a capability. Anything you encode in a string you will parse, and the parse will disagree with the printer. Prefer an enum, a numeric type, a small domain type, or a real aggregate. Students concatenate fields with a delimiter because it serializes without a library. The mix-up is between a representation for humans and a representation for the program. The consequence of the delimited string is a value that cannot be validated until something splits it, and a split that breaks when a field contains the delimiter. If the parts have meaning, give them types before you store the combination.

#### Item 63 — Beware the performance of string concatenation

Strings are immutable. A loop that does `s = s + piece` copies the growing prefix every time, so a long build is quadratic. A `StringBuilder` appends. Students write the `+` because it is obviously correct for two pieces and then put it in a loop over a user-controlled list. The mix-up is between a convenient expression for a handful of parts and an accumulator. The consequence is a request that gets slower as the square of the output size, often in a place that looked too small to profile. Use a builder when the number of pieces is not tiny and fixed. The one-line concatenation of a few literals is fine.

#### Item 64 — Refer to objects by their interfaces

A variable's type should be the interface the caller needs, not the implementation they happened to construct. `List` and `Map` leave you free to switch implementations. The concrete class in the type position becomes a promise that this is specifically an `ArrayList` or a `HashMap`, including implementation details you did not mean to publish. Students declare the implementation type because that is what `new` returned. The mix-up is between the object you constructed and the contract you want the rest of the method to see. The consequence of the concrete type is a method that cannot accept the other list you already have, and a public signature you cannot change when the implementation changes.

#### Item 65 — Prefer interfaces to reflection

Reflection can load a class by name and call a method the compiler has not checked. The cost is verbosity, lost compile-time checking, and slower calls. Use it at a boundary where you truly do not know the type until runtime, then cast to a known interface and do the rest of the work in ordinary code. Students reflect into their own classes to set private fields in tests, or to avoid a dependency they could have expressed as an interface. The mix-up is between a plugin boundary and ordinary code that happens to want a shortcut. The consequence of widespread reflection is a refactor that compiles and fails at runtime, because the string name of the method was never part of the type check.

#### Item 66 — Use native methods judiciously

JNI lets Java call native code for a platform facility or a library you cannot port. It also leaves the safety and the garbage-collector assumptions of Java. Native memory is a leak the collector will not see. A crash in native code takes down the process. Students rewrite a small routine in C because they expect it to be faster, without measuring the crossing cost. The mix-up is between access to a capability Java does not have and a performance guess. The consequence of the unnecessary native method is a build, a debugger, and a failure mode your Java tests do not cover. Use native code when the capability is the reason. Keep the surface small.

#### Item 67 — Optimize judiciously

Most guesses about which line is slow are wrong, and a public API that exposes a slow representation cannot be fixed without breaking callers. Do not contort a program for speed before it is correct, and do not paint an API corner. When something is slow, measure, then change the hot part. Students either micro-optimize the first draft, or they cite this item as a reason to ignore a quadratic loop already on the request path. The mix-up is between premature tuning and refusing to measure a known cost. The consequence of guessing is complicated code that is not faster.

#### Item 68 — Adhere to generally accepted naming conventions

Java's conventions are part of how readers parse code: types in camel case starting with a capital, methods and fields starting lower, constants in capitals with underscores, packages in lowercase. A method that looks like a field, or a constant that looks like a class, forces every reader to stop. Special names the platform recognizes, such as `toString` or a field's accessor pattern, are conventions with mechanical consequences. Students invent a local house style that contradicts the JDK. The mix-up is between taste and a shared dialect. The consequence of the odd name is a reviewer who misreads a call, or a bean tool that does not find the property. Follow the platform's spelling unless you have a domain term that is intentionally different, and then use it consistently.

### Ch 10 — Exceptions

#### Item 69 — Use exceptions only for exceptional conditions

An exception is a transfer of control for a failure the method cannot finish. Using it as a branch, "throw when the loop is done," or "probe by catching `IndexOutOfBoundsException`," makes ordinary control flow expensive and invisible. A method that expects a condition should return a value that says so, or offer a check. Students use a catch as an if because the exception is already in the library. The mix-up is between a rare failure and an expected case. The consequence is a hot path that allocates stack traces, and a caller who cannot see the real control flow. Save exceptions for the cases the method's contract calls failure.

#### Item 70 — Use checked exceptions for recoverable conditions and runtime exceptions for programming errors

A checked exception forces the caller to handle or declare a condition they might recover from: a missing file, a validation failure the user can fix. A runtime exception signals a bug: a broken precondition, a violated invariant. Callers should not be forced to catch those. Students make every failure checked, so callers catch and ignore them, or they make every failure unchecked, so recoverable cases have no type-level reminder. The mix-up is between a condition the caller can repair and a bug the caller cannot. The consequence of the wrong kind is either an API nobody can call without an empty catch, or a failure that surfaces only as a crash with no documented recovery.

#### Item 71 — Avoid unnecessary use of checked exceptions

A checked exception is justified when the caller can do something specific and the condition is real. If the only honest response is to abort, a checked exception adds declaration noise and encourages an empty catch. If the condition can be avoided with a state test, a test-and-call API may be clearer than a catch. Students add checked exceptions to be "explicit" about every internal failure of a private helper. The mix-up is between explicitness and a burden on every caller, including callers who cannot recover. The consequence is `throws Exception` at the top of the program, which erases the information the checked type was supposed to carry. Keep a checked exception only when recovery is plausible.

#### Item 72 — Favor the use of standard exceptions

The platform already has exceptions for illegal arguments, illegal state, unsupported operations, index errors, and nulls. Reusing them lets callers catch a category they already understand. A custom exception is worth it when the caller must distinguish this failure from the standard one and recover differently, or when you need fields the standard type does not carry. Students declare a new exception type per method. The mix-up is between a specific name and specific handling. The consequence of the unique type is catch blocks that cannot be shared and a hierarchy nobody remembers. Use the standard type unless the caller will branch on yours.

#### Item 73 — Throw exceptions appropriate to the abstraction

A method should throw exceptions at the level of the promise it made. A persistence exception leaking out of a domain service tells the caller about a layer they should not see, and it couples them to that layer's types. Catch the lower exception at the boundary and throw one that matches the higher abstraction, chaining the cause so the log still has the detail. Students either swallow the low-level exception or declare it on every method up the stack. The mix-up is between preserving the cause and exposing the lower type. The consequence of the leak is an API whose throws clause changes when you change databases. The consequence of swallowing is a failure with no cause. Translate, and chain.

#### Item 74 — Document all exceptions thrown by each method

Callers can only handle what they know about. Checked exceptions appear in the signature. Unchecked ones do not, so the doc comment is where a public method says which runtime exceptions it throws and why. A documentation comment that lists them is part of the contract, not a courtesy. Students document the happy path and let the unchecked exceptions be a surprise found in production. The mix-up is between "the compiler does not force it" and "the caller does not know." The consequence is a caller who cannot distinguish a programming error they should fix from a condition they should retry. Document every exception a careful caller might catch or provoke.

#### Item 75 — Include failure-capture information in detail messages

An exception's message is what a responder has when the throw site is gone. Include the values that failed: the index, the id, the expected state. "Invalid input" without the input forces someone to reproduce the bug to learn what was invalid. Students log the data only at the catch, often on another machine. The mix-up is between a message for the author of the throw and a message for the person who was not there. The consequence of the empty message is a page that cannot be diagnosed from the stack trace you already have.

#### Item 76 — Strive for failure atomicity

A method that throws should leave the object in the state it had before the call. Callers will catch the exception and keep using the object. If you mutated two fields and then threw on the third, the object now violates its invariant and the catch cannot undo what it cannot see. Check preconditions before you mutate, or mutate a temporary and swap, or roll back. Students update fields in place and throw when a later check fails. The mix-up is between "the method failed" and "the object is unchanged." The consequence of the partial update is a catch block that handles the exception and then trips over the corrupt object on the next call. Make the failure atomic when the object will be used again.

#### Item 77 — Don't ignore exceptions

An empty catch block is a decision that the failure does not matter. Sometimes that decision is real, and then the comment should say why. Most of the time the empty block is a warning the author did not want to handle. The failure is still real. Students catch `Exception` so the method compiles, especially on a close or an interrupt. The mix-up is between handling a failure and silencing the compiler. The consequence is a system that continues in a state the exception was trying to stop: a half-written file, a thread that swallowed an interrupt, a security check that was logged nowhere. Handle it, propagate it, or explain in the catch why ignoring it is safe.

### Ch 11 — Concurrency

#### Item 78 — Synchronize access to shared mutable data

If more than one thread can touch mutable state, the access needs a synchronization policy. A lock or a concurrent collection gives mutual exclusion and the visibility that one thread's writes are seen by the other. A write with no happens-before edge can stay invisible, even to a reader who checks a flag set "after" it. Students mark one flag `volatile` and assume nearby fields are covered. The mix-up is between atomicity of a single access and visibility of a set of writes. The consequence is a torn or stale object and a bug the debugger will not reproduce. Name the lock that guards the state, and take it.

#### Item 79 — Avoid excessive synchronization

Synchronization has a cost, and it has a correctness trap: a lock held while you call alien code, including an overridable method or a callback the client provided, can deadlock or see the object mid-update. Do as little as possible inside the lock. Prefer concurrent collections and designs that do not share mutable state over a big synchronized class. Students synchronize every method on a public class and call that thread-safe. The mix-up is between "each method takes the lock" and "the caller's compound action is safe." The consequence of the synchronized-everything class is either terrible throughput or a false sense of safety, because the caller needed two methods to be atomic together and they were not. Synchronize the smallest critical section that protects an invariant.

#### Item 80 — Prefer executors, tasks, and streams to threads

`Thread` is a low-level handle. Creating one per request leaks threads until the process dies. An executor runs tasks, which is the unit of work, and a parallel stream is only the data-parallel case. Threads are not the answer to asynchronous work: starting one does not bound the pool or return the failure. Students spawn threads inside a request so the caller does not block. The mix-up is between asynchrony and a raw thread. The consequence is an unbounded thread count and an exception on a thread nobody joins. Submit a task to an executor you sized on purpose.

#### Item 81 — Prefer concurrency utilities to wait and notify

`wait` and `notify` are easy to get wrong: you must hold the lock, you must wait in a loop because of spurious wakeups, and you must notify the right condition. The platform's concurrency utilities already encode the patterns you would build: thread pools, latches, barriers, semaphores, blocking queues, and completable futures. Students reimplement a work queue with `wait` and `notify` as an exercise that ships. The mix-up is between knowing the primitive and using it in production code. The consequence of the hand-rolled condition is a lost wakeup, a thread that waits forever, or a signal that wakes a thread which then waits again because the condition was not rechecked. Use the utility that matches the coordination problem.

#### Item 82 — Document thread safety

"Thread-safe" is not one property. A class may be immutable, so it needs no synchronization from callers. It may be unconditionally thread-safe, with its own locking. It may be conditionally thread-safe, safe for some methods only if the caller holds a lock. It may be not thread-safe, or it may be hostile to any external synchronization. Callers cannot guess which. Students write "thread-safe" in a class comment and synchronize one method. The mix-up is between a label and a policy that says which lock guards which state. The consequence of the missing policy is a caller who adds their own lock, deadlocks with yours, or shares an instance that was only safe on one thread. Document the policy in the same place you document the rest of the contract.

#### Item 83 — Use lazy initialization judiciously

Lazy initialization delays a cost until first use, and it adds a race unless the initialization is safe. A static holder class or a concurrent construct can make the race-free version reasonable. An unsynchronized check-then-set on an instance field is a bug, not an optimization. Students lazy-initialize everything to "keep construction cheap," including fields that are always used and cheap to compute. The mix-up is between a measured saving and a second, subtler concurrency bug. The consequence of the racy lazy field is two instances of a thing you meant to be singular, or a field that one thread sees half-written. Initialize normally unless the cost is real and the safe lazy form is still readable.

#### Item 84 — Don't depend on the thread scheduler

`Thread.yield`, priority tweaks, and `sleep` used to "fix" a race are not a synchronization policy. The scheduler may ignore the hint. A program that works because a sleep usually gives the other thread time will fail under load, on a different core count, or on a quieter machine. Correctness comes from locks, concurrent utilities, and tasks that wait for a condition. Students add a sleep to a test that flakes. The mix-up is between slowing a race down and removing it. The consequence is a test that passes on the laptop and fails in continuous integration, or a production hang when the "other thread" was not scheduled in time. If a thread must wait, wait on the condition that makes the work ready.

### Ch 12 — Serialization

#### Item 85 — Prefer alternatives to Java serialization

Java serialization turns a byte stream into objects, including types and graphs the stream itself names. That is a large attack surface: gadget chains have repeatedly turned deserialization of untrusted data into remote code execution. It is also a brittle persistence format. Prefer a format you control, such as JSON or a schema-based encoding, that constructs objects through ordinary constructors. Students enable Java serialization because a framework already implements `Serializable`, or because a queue "just works" if the payload is serializable. The mix-up is between convenience for trusted in-process copies and a decoder for data an attacker can supply. The consequence of deserializing untrusted bytes with the platform mechanism is an incident class that does not look like a bug in your business logic. Do not accept those bytes across a trust boundary.

#### Item 86 — Implement Serializable with great caution

`Serializable` publishes an extra constructor: the deserialization mechanism. It freezes a representation, because the private fields become part of the exported form, and it forces you to think about every future version of the class. A superclass that is serializable drags subclasses along. The cost is not one marker interface. Students add `implements Serializable` so a field can cross a session or a queue, without deciding the serialized form. The mix-up is between "the object can be saved" and "this exact field layout is now a public contract." The consequence is a class you cannot refactor, because old bytes still arrive, and a new field that breaks those bytes or, worse, is left under attacker control. Implement it only with a written story for versioning and validation.

#### Item 87 — Consider using a custom serialized form

The default serialized form writes the physical fields, including representation you meant to keep private, caches, and objects that are not really part of the logical state. A custom form writes the logical state and reconstructs the rest in `readObject`. That is more work and a smaller, more stable contract. Students accept the default because it requires no code. The mix-up is between the fields you happen to have and the state you meant to export. The consequence of the default form is a stream that contains a cache, a logger, or a collection's internal buckets, so a later refactor of private fields breaks compatibility or leaks internal structure into a file you do not control. Serialize the logical content.

#### Item 88 — Write readObject methods defensively

`readObject` is a constructor that hostile input can call. It must check the same invariants a constructor would check, and it must defensively copy mutable components from the stream before it validates them. The stream can hand you an object and keep a reference to mutate it afterward. Students treat `readObject` as a boring inverse of `writeObject` and assign the fields straight through. The mix-up is between data your program wrote and data an attacker wrote in the same format. The consequence of the trusting read is an instance that violates its invariants, or a mutable internal collection the attacker still holds. Validate, copy, and do not call overridable methods while the object is half-built.

#### Item 89 — For instance control, prefer enum types to readResolve

A serializable singleton can be tricked into a second instance unless deserialization returns the canonical object. `readResolve` is that hook, and it fails if a superclass leaks the half-built instance before the hook runs. An enum gets instance control from the language, including across serialization. Students add `readResolve` and call the class a singleton. The mix-up is between a method that tries to collapse instances and a type the platform will not instantiate twice. The consequence of the flawed hook is two singletons, one of which skipped the constructor's checks. Prefer an enum when the set of instances is fixed and the type must be serializable.

#### Item 90 — Consider serialization proxies instead of serialized instances

A serialization proxy is a small static nested class that represents the logical state and is the only thing the stream actually contains. `writeReplace` on the real class writes the proxy. The proxy's `readResolve` builds a new real instance through the normal constructor, so every check still runs. The real class can then reject direct deserialization. Students keep customizing `readObject` on the class itself as the checks multiply. The mix-up is between patching deserialization and not letting the serialized form be the live object. The consequence of the ever-richer `readObject` is a second constructor that drifts from the first. A proxy keeps one construction path. It does not make Java serialization safe for untrusted input. It makes a class you must serialize harder to break.

## Why it belongs in Mithril

- **APIs:** accessibility, documented contracts, and failure behavior are part of a change review even when the language is not Java.
- **Correctness:** equality and hashing, immutability, defensive copies, and concurrency policy are where quiet bugs become production incidents.
- **Limits:** the mechanisms are Java's. The decision to check a public boundary, and not to deserialize untrusted platform-serialized bytes, is the part to keep in other stacks.

## Sources read

- https://www.pearson.com/en-us/subject-catalog/p/Bloch-Effective-Java-3rd-Edition/P200000000138/9780134686042
- https://www.lehmanns.ch/media/113487026
