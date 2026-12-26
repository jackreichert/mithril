---
title: Tidy First? A Personal Exercise in Empirical Software Design
author: Kent Beck
year: 2023
category: Canon
focus: tidyings, structure vs behavior, coupling/cohesion, software design economics
---

# Tidy First? — Kent Beck (2023)

Local copy: none. This note is from public chapter guides, not a local book.

A tidying is a tiny structural change, smaller than the refactorings people schedule as projects. The book teaches the moves, then when to make them, then why the timing is an economic choice. The question mark in the title is the point: seeing a mess does not mean you must clean it now.

## Part I — Tidyings

### Ch 1 — Guard Clauses

Nested conditionals force the reader to hold a stack of preconditions before the interesting work. A guard clause reverses the test and returns the trivial result immediately, so the rest of the function is the normal path at the left margin. Students still cite a single-exit rule from languages that needed it for cleanup. In a language with structured returns, one exit is a style preference that hides the main path. The consequence of leaving the nest is that the next edit adds another indent and another missed case, and reviewers argue about braces instead of the behavior. The tidying does not change what the function returns. It changes whether a reader can see that. After the guards, the normal path can be read and tested without reconstructing the nest.

### Ch 2 — Dead Code

Code that cannot run still costs attention, and it lies about what the system does. Delete it. Version control is the archive, not a comment block and not a flag that is always false. Students comment the block out "in case we need it," which preserves a path nobody can execute and everyone must read. The mix-up is between a feature you might want later and instructions that are already unreachable. The consequence is a future change that "fixes" the dead branch, or a reader who copies it back to life. If you are unsure it is dead, the tidying is to make the uncertainty obvious, not to keep both stories. If a flag is the only caller and that flag cannot be true, delete the flag and the body together.

### Ch 3 — Normalize Symmetries

When two paths do the same job, they should look the same, so a real difference is visible as a difference. Drift in shape, order, or names makes the reader hunt for a distinction that is not there. Students treat symmetry as aesthetics. It is a diff tool for humans. The thing people mix up is making code look similar when the behavior is not similar, which hides a bug inside a rhyme. Normalize only the parts that are the same job. The consequence of leaving accidental asymmetry is a review that misses the one line that matters, because every line looks equally special. Match the shared shape, then let whatever still differs be the line a review should discuss.

### Ch 4 — New Interface, Old Implementation

You can often see the interface you wish the code had before you can afford the implementation you wish it had. Write that interface and implement it by calling the old one. Callers of the new shape get a clean contract. The old mess remains, but it is behind one door. Students either rewrite the body immediately, coupling the tidying to a behavior risk, or they refuse the new name until the perfect design arrives. The wrapper is the tidying. The consequence of skipping it is that every caller keeps speaking the old, awkward contract, so the eventual extraction has to edit the whole pile at once. Callers can move one at a time, which is what keeps this tidying reversible.

### Ch 5 — Reading Order

A file is read more often than it is written, and readers need concepts in the order they need them, not the order the author discovered them. Put the entry point and the vocabulary first. Helpers follow the code that uses them. Students preserve chronological order as if the file were a diary, or they sort alphabetically and call it neutral. Alphabetical order is a search strategy, not an explanation. The consequence of a historical file is that every new reader reconstructs the story before they can change it, and the cost of the next edit includes that reconstruction. The first screen of the file should answer what the file is for, before it answers how any helper works. Helpers belong after the reader has a reason to care.

### Ch 6 — Cohesion Order

Before you extract anything, put the pieces that change together next to each other. Cohesion in space makes the real boundary visible. A premature extraction freezes a boundary you guessed from a distance. Students reach for a new file as soon as a function feels long, which scatters a single concept across names they then have to keep in sync. The mix-up is between "long" and "two jobs." Length is not the smell. Mixed reasons to change are. The consequence of extracting first is a helper that takes half its caller's locals and still does not name a real concept. Code that sits together is also cheaper to extract later, which is why this ordering comes before any new helper.

### Ch 7 — Move Declaration and Initialization Together

A variable declared far from its first value forces the reader to remember an empty name across unrelated lines. Move the declaration to the initialization, in the smallest scope that still tells the truth. Students declare everything at the top because a course taught them to, or they reuse one variable for two lives. Reuse looks thrifty and makes the second meaning lie about the first. The consequence is a reader who tracks a value that is not live yet, and a later edit that uses the variable before it means anything. Narrow scope is a tidying, not a performance trick. If the declaration cannot move down next to the value, the name is probably living two lives. Two lives need two names.

### Ch 8 — Explaining Variables

A dense expression asks the reader to be the compiler. Name the subexpression with a variable whose name says what the value means in the domain. The computer does not need the name. The next reader does. Students either leave a boolean soup, or they name a variable `temp` and think they have explained it. A name that restates the tokens (`valueTimesTwo`) is not an explanation. A name that states the role (`overdrawn`) is. The consequence of the unnamed expression is a defect in one clause that nobody can point at in review, because the clause never had a handle. The name is a claim about which part of the expression the next reader is allowed to care about. A vague name is still an unnamed expression.

### Ch 9 — Explaining Constants

A literal in logic is a decision with no name. Replace it with a constant whose name says what the number means, not what the number is. `86400` and `SECONDS_PER_DAY` are the same value and different reading costs. Students extract every literal, including ones that appear once in a context that is already clear, or they leave the magic number because "everyone knows" it. The mix-up is between a constant that carries a domain decision and a digit that is the whole story. The consequence of the unnamed decision is a second copy of the literal that drifts, so two parts of the system disagree about the same threshold. Keep the name next to the decision it records, not in a drawer of unrelated numbers.

### Ch 10 — Explicit Parameters

Hidden inputs — a grab into a map, an environment variable, a field set by someone else — make a function's contract smaller on the page than it is in reality. Pass the value in. The signature gets longer and the dependency gets honest. Students fear long parameter lists and "clean them up" by reaching back into ambient state, which hides the coupling instead of removing it. The mix-up is between a long list, which you can see, and a short list that lies. The consequence of the hidden input is a test that passes only in one process environment, and a change to that environment that breaks a caller nobody knew was coupled. A longer signature is a successful tidying when every added name is a real input the body already used.

### Ch 11 — Chunk Statements

A blank line is a claim that the story just changed beat. Group statements that are one step, and separate the next step, so a reader can take the function in paragraphs. Students either never break the block, forcing a linear slog, or they sprinkle blank lines as decoration with no shift in meaning. Decoration trains readers to ignore the signal. The tidying is the paragraph, not the whitespace character. The consequence of an unbroken block is that a reviewer cannot see where to put the next step, so they put it in the middle of the previous one. If you cannot say what the paragraph does in a few words, it is not one chunk yet. Split it. Then separate the next beat.

### Ch 12 — Extract Helper

Once a chunk has a name you can say out loud, and a boundary that does not leak half the caller's locals, pull it into a helper. The name becomes the comment you do not have to write. Extracting before that clarity produces a function that is only "the bottom half." Students extract to satisfy a line limit. A line limit is not a concept. The mix-up is between a named idea and a relocated block. The consequence of a bad extraction is more navigation and the same confusion, plus a helper that cannot be tested because it is not about anything. Wait until the chunk is already a paragraph. A helper that still has to be narrated in terms of the caller's locals is not ready to leave.

### Ch 13 — One Pile

Sometimes the damage is too many tiny pieces. Inline them back into one place so you can see the whole behavior, then split again on the boundaries you can now see. Students treat "smaller functions" as a one-way moral law and refuse to inline. Fragmentation can be as opaque as a single giant procedure, because the behavior exists only in the reader's stack. The mix-up is between a deep module with a small interface and a pile of pass-throughs. The consequence of refusing to reassemble is a design that stays wrong because nobody can see it all at once. One pile is a temporary vantage point, not the destination. Inlining is the safe direction when those fragments have no other caller you still mean to keep.

### Ch 14 — Explaining Comments

A comment earns its place when the code cannot say the thing: why a surprising constraint exists, what will break if you "fix" the oddity, which bug this guards. Put that comment on the code it protects. Students comment what the next line does, which the next line already says, or they refuse all comments because "code should be self-explanatory." Self-explanatory code does not record a forgotten external constraint. The consequence of a missing why is a cleanup that removes the odd line and reopens the incident. The consequence of a restating comment is a second source of truth that rots on the next edit. Write the sentence you would say to a teammate who is about to simplify the odd line away.

### Ch 15 — Delete Redundant Comments

A comment that repeats the code will diverge from the code. Delete it. The code remains. The lie does not. Students keep the comment because deleting text feels like deleting knowledge, or because a policy requires a comment on every function. A mandated restatement is noise with authority. The mix-up is between a comment that holds a fact the code lacks and a comment that holds the same fact worse. The consequence of the redundant comment is that the next reader trusts it, changes the code, and ships the behavior the comment no longer describes. When the comment and the code disagree, repair the one you will keep and delete the other. A policy that requires a comment on every block manufactures this drift.

## Part II — Managing

### Ch 16 — Separate Tidying

A tidying and a behavior change are different reviews. Put them in different commits, often in different changes, so a reviewer can check structure without re-deriving the feature, and can revert one without the other. Students mix them because the tidying was "part of" the feature, and the diff becomes impossible to read. The mix-up is between a change that must preserve observable behavior and a change that is supposed to alter it. The consequence of the mixture is a review that rubber-stamps both, or a revert that throws away the good half. This is the two-hats rule at the scale of an hour. A reviewer should be able to say that the tidying diff preserves behavior without rereading the feature.

### Ch 17 — Chaining

One tidying reveals the next. A guard clause makes a chunk visible. The chunk wants a name. The name wants a better parameter list. Let the chain run while each step stays a tidying, and notice when the chain has become a project. Students either stop after one cosmetic step, leaving the revealed mess, or they follow the chain into a redesign they did not mean to start. The mix-up is between a sequence of reversible tidyings and a new design with a new behavior. The consequence of an unnoticed chain is a half-finished structure sitting in the same change as the feature you still owe. Stop the chain at the first step that would change what a test observes.

### Ch 18 — Batch Sizes

Small batches are easier to review, less likely to conflict, and cheaper to revert. A tidying batch should be boring. Students batch a week's cleanups into one change because the overhead of asking for review feels larger than the diff. That overhead is real, and it is still cheaper than a review nobody can finish. The mix-up is between batching to reduce ceremony and batching until the ceremony returns as confusion. The consequence of the giant tidying diff is that it merges late, conflicts with the feature work, and gets skimmed. Ship the tidyings in the smallest batches the review system will actually look at. If the review comments are mostly about how much you included, the batch size was the defect.

### Ch 19 — Rhythm

Tidying is minutes to an hour, inside the work you are already doing. If a tidying wants a plan, a ticket, and a design review, it has stopped being a tidying. Step back and decide again whether the larger design is worth it. Students turn "tidy first" into a cleanup sprint, which is the project the book is trying to make unnecessary. The mix-up is between a personal design habit and a scheduled refactoring initiative. The consequence of the sprint is that tidying happens only when someone approves a project, so the code rots between approvals. Keep the rhythm short enough that you do not need permission. Once a tidying needs its own multi-day branch, it has left the rhythm and needs a new decision.

### Ch 20 — Getting Untangled

Sometimes behavior changes and tidyings are already in the same working tree. Untangling by hand is error-prone. Prefer to set the mixture aside, restore a clean base, and reapply the tidying and the behavior as separate steps. Students try to splice the diff apart line by line under time pressure and miss a line that belonged to the other hat. The mix-up is between sunk cost in the messy tree and the cost of rebuilding two clean changes. Rebuilding is usually cheaper. The consequence of shipping the tangle is a revert that cannot choose which half to keep when one half is wrong. Keep the tangled patch where you can reread it, then replay the work as two clean stories.

### Ch 21 — First, After, Later, Never

Tidy first when the mess is in the way of the change you are about to make. Tidy after when the change taught you the shape and the patch is still fresh. Tidy later when you will not touch this code now. Tidy never when the code will not change, or the option is worth less than the effort. Students hear the title as "always tidy first," which spends today's money on structure you may never need. The mix-up is between a mess that blocks this change and a mess that offends you. The consequence of always-first is a design hobby that delays the behavior. The consequence of never is a change made expensive on purpose. If you cannot name the change the tidying would cheapen, the honest answers are later and never.

## Part III — Theory

### Ch 22 — Beneficially Relating Elements

Software design, in this book's terms, is arranging elements and the relationships between them so the arrangement helps you. Elements are the pieces you can point at. Relationships are the ways a change in one reaches another. "Beneficial" is doing the work from your side, not from an abstract notion of elegance. Students hear design as a drawing that precedes code, or as a moral property of the diagram. The tidying chapters were already design. They were beneficial rearrangements at the smallest scale. The consequence of waiting for a design phase is that relationships form accidentally and you call the result "legacy" as if it had a different cause. A tidying counts as beneficial when the next change, which may be yours tomorrow, costs less because of it.

### Ch 23 — Structure and Behavior

Behavior is what the system does for someone today. Structure is how expensive it will be to change that behavior tomorrow. Both create value. A feature is behavior. A tidying is a purchase of structure. Students collapse them into "working software" and treat structure as optional polish, or they polish structure and do not ship behavior. The mix-up is costly because the two values have different clocks. Behavior is cash now. Structure is the ability to buy different behavior later. The consequence of shipping only behavior is a system that cannot accept the next cash-producing change. The consequence of shipping only structure is an elegant system nobody needed. A change should be mostly one of those values, so you can price it, not a blend you cannot revert by half.

### Ch 24 — Economics: Time Value and Optionality

Once structure and behavior are both value, the argument between them is financial. Money now is not money later. The chance to change your mind later is also worth something. Design discussions that stay in taste never end, because both sides are pointing at a real value. Students want a principle that says "clean code" or "ship it" in every case. The principle is a comparison of discounted cost against the value of the option the structure preserves. The consequence of skipping the comparison is either a rewrite you cannot afford or a mess you will pay interest on every week. The next chapters pull the two sides of that comparison apart. Taste is what remains when you refuse to say which of those two values you are buying.

### Ch 25 — A Dollar Today Versus a Dollar Tomorrow

A payoff you might receive later is worth less than the same payoff today, because today you can use it and because later may not arrive. That discounting argues against tidying for a hypothetical future. If you are not about to change the code, cleaning it spends certain effort for an uncertain return. Students who like order experience this chapter as permission to be careless. It is permission to not tidy code you will not touch. The mix-up is between discounting and neglect of code you are changing now. The consequence of tidying everything in sight is a delay of today's behavior in exchange for an option you never exercise. Code you already plan to delete is the clearest case of a tomorrow you should not prepay.

### Ch 26 — Options

A messy module you must change is an option you will have to buy at a high strike price. Tidying first can cheapen that exercise. Options are valuable when volatility is high: you do not know the next change, but you know there will be one, and the cost of being wrong is large. Students treat options as a metaphor for "flexibility" and add abstraction layers that are not options on a real decision. An option has an underlying change you might want to make. If you cannot name it, you do not have an option. You have a speculative framework. The consequence of fake options is coupling to the framework, which is a new cost, not a new choice.

### Ch 27 — Options Versus Cash Flows

Discounting says wait. Option value says tidy when a likely change would otherwise be expensive. The reconciliation is local. Tidy when the expected cost of changing the mess exceeds the cost of tidying it now, and do not tidy to feel ready. Students want the inequality as a formula with numbers they do not have. The practical form is the question in the title of the book, asked against a specific change, not against an aesthetic. The consequence of ignoring option value is a sequence of features that each take longer, until the team declares a rewrite. The consequence of ignoring discounting is a cleanup that lands the week before the code is deleted. Ask the question of the change in front of you, not of the repository in the abstract.

### Ch 28 — Reversible Structure Changes

Tidyings are safe to do aggressively because you can put them back. Reversibility is the property that makes a small structural change cheap in downside, not just small in diff size. A behavior change is harder to reverse once users have seen it. Students treat every diff as equally dangerous and wrap tidyings in the same ceremony as a migration, or they make an irreversible "cleanup" that also changes results. The mix-up is between reversible structure and a one-way transformation. The consequence of losing reversibility is that the tidying needs the full risk process, which means it will not happen at the rhythm in the managing chapters. If reverting the tidying would also revert the feature, the two were never separate changes.

### Ch 29 — Coupling

Two elements are coupled, in the operational sense used here, when a change to one forces a change to the other. That definition is about cost, not about whether a diagram shows a line. Coupling is what makes the option expensive to exercise. Students use "coupled" to mean "these files import each other" and miss temporal coupling, data coupling, and two teams that must ship together. They also call any dependency a defect. A dependency that does not force joint change is not the expensive kind. The consequence of unnamed coupling is surprise: the "small" change edits ten modules, and the estimate was a lie. Recent diffs are the evidence: elements that change together are coupled, whatever the diagram claims.

### Ch 30 — Constantine's Equivalence

The cost of software is approximately the cost of changing it, and the cost of change is approximately the cost of coupling. That chain is the reason tidying has an economic story at all. If change were free, structure would not matter. If coupling did not dominate change, rearranging elements would be a hobby. Students memorize the slogan and still estimate work as typing speed. The mix-up is between the cost to write a feature the first time and the cost to live with the relationships it created. The consequence of budgeting only the first writing is a system whose second change costs more than the first feature earned. An estimate that prices only typing will be confident, short, and wrong on the second change.

### Ch 31 — Coupling Versus Decoupling

Decoupling is not free and is not always beneficial. An interface, a new service, or an abstraction has a cost to build, to understand, and to change when you guessed the boundary wrong. Decouple where a real change forces joint edits you cannot afford. Leave the coupling that does not bite. Students decouple on principle and produce a layer that every change still crosses, so the coupling remains and the navigation got worse. The mix-up is between the absence of an import and the absence of a forced co-change. The consequence of reflexive decoupling is more elements and the same expensive relationship, plus a new one to the abstraction. Keep a coupling that has been stable, and spend the decoupling effort on one that moved last month.

### Ch 32 — Cohesion

Cohesion is the complementary move: put together the elements that change for the same reason, so one change lands in one place. High cohesion makes the coupling you do have local and readable. Low cohesion spreads one reason to change across the system, which is coupling experienced as a scavenger hunt. Students hear cohesion as "belongs in the same domain noun" and group by entity while the changes cut across entities. The test is empirical. Which elements did the last few changes touch together? The consequence of grouping by a taxonomy instead of by change is a package diagram that looks organized and a diff that still touches all of it. A package that matches a taxonomy but not the diffs will not make the next change land in one place.

### Ch 33 — Conclusion

The three parts are one habit. Tidyings are the moves. Managing is the decision to use them in small reversible batches, separate from behavior. Theory is why the decision is sometimes yes and often no: structure buys options, cash now discounts those options, and coupling prices the exercise. Students adopt the catalog and skip the question mark, or they adopt the economics as a reason never to tidy the code they are in. The consequence of either half is the same bill, paid as slow changes or as cleanup projects. The practice is personal and daily because that is the scale at which reversibility still holds. Start with the tidying that cheapens today's change, and stop when the next tidying would not.

## Why it belongs in Mithril

- **Refactor:** separate structure from behavior, in batches small enough to review.
- **Design:** coupling is a forced co-change, not a moral score, and cohesion is how you localize it.
- **Limits:** the tidyings are prompts, not Fowler's mechanics. Use them to decide whether, not as the only how.

## Sources read

- https://tidyfirst.substack.com/p/tf-book-outline
- https://www.oreilly.co.jp/books/9784814400911/index.html
- https://www.oreilly.com/library/view/tidy-first/9781098151232/
