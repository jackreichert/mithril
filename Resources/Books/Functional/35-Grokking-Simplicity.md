---
title: Grokking Simplicity — Taming Complex Software with Functional Thinking
author: Eric Normand
year: 2021
category: Functional
focus: actions/calculations/data, immutability (copy-on-write), stratified design, first-class functions, functional architecture (onion + reactive)
---

# Grokking Simplicity — Eric Normand (2021)

JavaScript examples, no category theory. The PDF’s roadmap is nineteen chapters in two parts. Chapters 1 and 2 open the book. Part 1 starts at chapter 3 and ends with stratified design. Part 2 starts at chapter 10 with first-class values and ends with two architectures. Read in order. The exercises are part of the method: “it’s your turn” has answers, “noodle on it” does not.

## Per-chapter summary

### Ch 1 — Welcome to Grokking Simplicity

Functional thinking here is not a demand to ban effects or to learn a new syntax. It is a way to see which parts of a program are hard because they depend on time. The skill the rest of the book practices is separating code into actions, calculations, and data, then treating those categories differently. Actions are the part that makes a system scale painfully, because their meaning changes with when and how often they run. Calculations and data are where you want the decisions to live, because they can be tested and read without a schedule. The mix-up is functional programming with a language feature list. A programmer who never writes a monad can still use the distinction, and a programmer who sprinkles `map` over an unexamined side effect has not. The consequence of skipping the distinction is that every later technique, immutability included, looks like style instead of a way to shrink the code whose behavior depends on the clock.

### Ch 2 — Functional thinking in action

A worked tour, before the definitions get careful, of what the two parts will make possible. One side is recognizing actions, calculations, and data, pulling decisions out of the actions, and stacking the resulting functions in layers. The other side is first-class functions, tools that replace loops, and timelines for code that is running in more than one order. The point of seeing the ending first is to know why a discipline that feels fussy on a ten-line example pays off when the shopping cart, the email, and the retry are tangled. The mix-up is this chapter with the skill. A tour is not practice, and the book says the exercises, not the preview, are what make the categories stick. The consequence of treating the tour as the content is that stratified design and timelines arrive later as disconnected pictures instead of as the same distinction applied twice.

### Part 1 — Actions, calculations, and data

### Ch 3 — Distinguishing actions, calculations, and data

Every piece of a program is one of three things, and the classification is the practical skill. A calculation is a computation from inputs to outputs. Same inputs, same result, no effect on the outside, so it does not matter when or how often you run it. Data is inert facts. It does not run at all. An action is everything else: sending an email, reading the clock, writing a global, changing the DOM. The important spread rule is that a function that calls an action is an action. You cannot launder an effect by wrapping it. Calculations are the easy test surface. Data is the easy thing to inspect. Actions are the residue you have to design because the world really does have to be changed sometimes. The mix-up is an action with a calculation that happens to be called from one place today. Hidden inputs, a global read, a log, a random number, make the result depend on the call. The consequence is a codebase that is almost all actions, because one effect at the bottom infects every caller, and nothing is safe to reorder or retry.

### Ch 4 — Extracting calculations from actions

Once you can see the categories, the refactor is mechanical. Find the decision inside an action, the part that could be a pure function of its arguments, and move it out. What remains is a thin action: read the inputs the world is forcing on you, call the calculation, and perform the one effect. Passing data in and returning data out replaces reaching for a global or writing a field as a way to communicate. The calculation can be tested without the database, the clock, or the network. The action becomes boring on purpose. The mix-up is extracting a helper with extracting a calculation. A helper that still reads a global is a smaller action. The consequence of leaving the decision inside the effect is that every test of the business rule has to stage the effect, and a retry of the action retries the decision as if the decision were the dangerous part.

### Ch 5 — Improving the design of actions

Some actions cannot become calculations, because the email really must be sent. They can still be made less implicit. An input that was a global read becomes an argument. An output that was a mutation of a shared object becomes a return value. Each function should sit at one level of detail, so a function that both decides a policy and performs three different effects is still doing too much even after the obvious calculation is gone. The residue should be small, named for the effect, and called from a place that makes the ordering obvious. The mix-up is “we need this action” with “this action may do anything.” Necessity of one effect is not permission for hidden ones. The consequence of an action with implicit inputs is that you cannot replay it, compare two runs, or move it on a timeline without guessing what it closed over.

### Ch 6 — Staying immutable in a mutable language

JavaScript lets you mutate, so immutability is a discipline rather than a language rule. Copy-on-write is the discipline for code you control: copy the value, change the copy, return the copy. Callers who still hold the original do not observe the change, which is what makes a function that “updates” an array into a calculation. Shallow copy is enough when you replace a nested piece with another copy-on-write result instead of editing it in place. Arrays and objects both get the same three steps. The mix-up is a shallow copy with immutability of the whole tree. Copying the outer object and then mutating a nested object still shares the inner reference, so the other holder sees the write. The consequence is a bug that looks like a race or a haunted cache: two parts of the program thought they had their own data and did not.

### Ch 7 — Staying immutable with untrusted code

Copy-on-write fails at the boundary with code you did not write, because that code may mutate the object you passed it or the object it returned. Defensive copying copies on the way in and on the way out, deeply enough that the untrusted side cannot reach your structures and you cannot reach theirs. It is more expensive than copy-on-write and it is the right cost at a legacy or library edge. Inside the trusted region you keep the cheaper discipline. The mix-up is defensive copying with copy-on-write used everywhere, or a deep copy used once in the wrong direction. Copying what you send and then accepting a returned object that aliases your internals still shares state. The consequence of trusting a library not to mutate is an action hiding inside what you thought was a calculation, which reintroduces the spread rule from chapter 3 at the worst possible layer.

### Ch 8 — Stratified design: Part 1

Design, in the working definition here, is how calls are arranged into layers of meaning. A call graph that lets you draw horizontal strata, each function calling only the layer just below, keeps every function at one altitude. You can read a layer without the details under it. The first pattern is straightforward implementation: a function does what its name says by calling lower-level functions, not by open-coding their internals. The graph also shows what is reused and what is stable, which is where maintenance effort belongs. The mix-up is a layer with a folder. A directory does not make a stratum if functions in it reach across three levels of detail. The consequence of a flat or tangled call graph is that a change to a cart’s price rule requires understanding the DOM, the network, and the tax table in the same function, so nobody can change one meaning alone.

### Ch 9 — Stratified design: Part 2

Layers become a design you can maintain when the boundaries are explicit. An abstraction barrier hides a data structure behind a small set of operations, so callers do not know whether a cart is an array or a map. A minimal interface is the smallest set of operations that still lets the upper layer say what it means. Comfortable layers are ones a reader can hold: not so thin that every call is a one-line forwarder, not so thick that a function contains another layer’s concepts. This chapter uses those ideas to judge a design for change, testability, and reuse. The mix-up is a barrier with any wrapper function. A wrapper that still requires the caller to know the keys of the underlying object has not hidden anything. The consequence of a leaky barrier is that the upper layer hard-codes a structure, and the lower layer can never change shape without a rewrite of the business rules.

### Part 2 — First-class abstractions

### Ch 10 — First-class functions: Part 1

A first-class value can be named, passed, and returned. Languages already treat numbers that way. Treating functions that way lets you name a pattern that is not a value in the syntax: a `try/catch`, a loop, a logging wrapper. You copy the syntax into a function that takes the varying piece as a callback. The smell is two blocks that are the same except for the middle. The refactor replaces the middle with a function argument. Higher-order functions are what you get. They are ordinary calculations or actions depending on what they call, not a new category. The mix-up is a first-class function with an abstraction that is worth the indirection. Not every duplicated three lines should become a combinator. The consequence of refusing the tool is copy-paste of the dangerous part, the retry or the lock, which will be edited in one copy and not the other. The consequence of overusing it is control flow that can only be understood by jumping through callbacks.

### Ch 11 — First-class functions: Part 2

The same refactor applies in more places, and returning a function is the step that makes the pattern configurable. A function that returns a function can close over a policy, a limit, a logger, and hand back something the caller treats as a plain operation. That is how you add a behavior, once, without editing every call site that needs the same wrapper. The chapter’s caution is the one from the previous chapter, sharpened: the superpower is real and the stack traces get worse. Use it where the duplication is the variation of a known shape. The mix-up is partial application or a returned function with hidden global state. Closing over an argument is not the same as closing over a mutable cell the rest of the program writes. The consequence of the mutable capture is an action pretending to be a reusable calculation, which puts the timeline bugs of the later chapters inside the abstraction that was supposed to remove duplication.

### Ch 12 — Functional iteration

Most loops over arrays are one of three jobs. `map` builds a new array by transforming each element. `filter` builds a new array of the elements that pass a test. `reduce` folds the elements into one result. Each is a higher-order function, and each replaces the index, the push, and the accidental mutation with a named intent. Because they return new arrays, they fit copy-on-write. The loop you still write by hand is the one that is not one of these shapes, not the one you were merely used to. The mix-up is `reduce` with a loop that mutates an outer variable and happens to be written as a callback. If the callback pushes into an array from the enclosing scope, you are back in an action. The consequence is a function that looks like a calculation in the textbook and still shares a mutable buffer with its caller.

### Ch 13 — Chaining functional tools

`map`, `filter`, and `reduce` compose. A pipeline of them is a calculation that reads as a sequence of questions: keep these rows, pull this field, sum it. Naming the callback and, when the line gets long, the intermediate array is what keeps the chain readable. A chain can do more passes than a fused loop. That cost is sometimes the right trade for a program a person can change, and sometimes it is not. The chapter’s job is the judgment, not a rule that every loop becomes a chain. The mix-up is a chain with a faster program, or a chain of mutations with a chain of calculations. The consequence of fusing too early is a loop nobody can extend with one more business rule. The consequence of chaining side effects is an order-dependent pipeline that only looks pure.

### Ch 14 — Functional tools for nested data

Objects and maps need the same treatment as arrays. An update that copies the outer structure and replaces one field, and a nested update that does that at a path, let you change deep data without mutating the original. Recursion is how a tool walks a structure whose depth is not fixed. The design warning is that a path of keys threaded through the whole program means there is no abstraction barrier. The upper layer should call `setPrice`, not `nestedUpdate(cart, ['items', id, 'price'], value)`, or the stratification of chapters 8 and 9 has been undone. The mix-up is a nested update with a license to model everything as a deep dictionary. The consequence of deep nesting plus path updates scattered everywhere is a change to the shape of the data that must be hunted through every callback, which is the tangle stratification was meant to prevent.

### Ch 15 — Isolating timelines

Concurrency bugs are ordering bugs. A timeline diagram draws each sequence of actions as a line and shows the interleavings that are actually possible, not the one you saw while debugging. Shared resources and implicit ordering are what make two timelines interfere. The repairs that do not require a lock yet are the ones already practiced: do less sharing, make an action take its inputs explicitly, and move work into calculations that have no place on the timeline because they do not depend on when they run. The mix-up is a diagram of the happy interleaving with a diagram of the possible ones. The bug is in the order you did not draw. The consequence of skipping the diagram is a fix that handles the race you reproduced and leaves the other orders open.

### Ch 16 — Sharing resources between timelines

Some resources really are shared. The DOM update that must happen in a particular order is the example: two timelines that both touch it will corrupt the order even if each timeline is locally sensible. The remedy in the chapter is a queue built in plain JavaScript that serializes access. Timelines submit work. Only one piece of work touches the resource at a time. The others wait their turn. That is not a general locking library. It is a way to see that the resource, not the whole program, is what must be single-threaded. The mix-up is a queue with a lock around every read in the system. Serializing the one shared resource leaves the calculations concurrent. The consequence of locking everything is lost overlap. The consequence of locking nothing is an order bug the diagram in the previous chapter would have shown.

### Ch 17 — Coordinating timelines

Some actions are independent and then must join. Two requests can be in flight together, and a later action is wrong if it assumes the one that was sent first will return first. The coordination primitive here is a cut, a barrier that fires when every required party has arrived, plus a way to make completion happen once so a double callback does not run the join twice. The bug the chapter diagnoses is a race on the order of responses, not a race on a shared variable inside one function. Reordering which request you wait for, and refusing to run the continuation twice, removes the assumption. The mix-up is coordination with sharing. Two timelines that do not share data can still be wrong if the program assumes an order the network does not promise. The consequence of waiting on the first request you sent, rather than on the set you need, is a result that depends on which server answered faster.

### Ch 18 — Reactive and onion architectures

Two patterns, not one, close the part. Reactive architecture separates a cause from the effects that should follow. A piece of state, a cell, is updated in one place, and watchers run when it changes, so callers do not both change the data and remember every consequence. Onion architecture puts calculations and data in a core and actions in an outer layer. The core does not call the network. The outside performs effects and translates them into data the core can consume. They fit together: the core is stratified calculations, the shell is the timelines. The mix-up is either pattern with a framework mandate. The book is showing where actions are allowed to live, not selling a library. The consequence of a core that sends email is that the domain rule cannot be run twice in a test without sending email twice, which is the spread rule at architectural scale.

### Ch 19 — The functional journey ahead

The skills are the categories, the immutability disciplines, the layers, the higher-order tools, and the timelines. The closing advice is to practice them on the code you have, in pieces, without announcing a rewrite, because a boss and a running system are constraints, not objections to the method. Another language can make some of the disciplines the default. The theory, monads included, is optional further study, not the entrance requirement this book refused. Functional programming sits beside other paradigms rather than ending them. The mix-up is finishing the book with having the habit. The consequence of a wholesale rewrite in the name of purity is a branch that never lands, which teaches the team that the distinction was a lifestyle instead of a way to make the next change smaller.
