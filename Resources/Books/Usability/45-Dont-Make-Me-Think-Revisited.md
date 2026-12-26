---
title: Don't Make Me Think, Revisited — A Common Sense Approach to Web Usability
authors: Steve Krug
year: 2014
category: Usability & Interaction Design
focus: Usability, navigation, visual hierarchy, interface conventions, mobile design, and lightweight user testing
---

<!-- markdownlint-disable MD025 -->

# Don't Make Me Think, Revisited — Steve Krug (2014)

Krug's central claim is that usable interfaces minimize unnecessary thought: people should be able to recognize what matters, understand what is clickable, and predict what will happen without decoding the designer's intent. The third edition (copyright 2014; preface dated November 2013) keeps that claim and adds mobile, goodwill, and accessibility to the original web advice. Its examples are mostly websites. The same friction shows up in any product where someone must orient, choose, and recover.

## Guiding principles

### Ch 1 — Don't Make Me Think

People ask for the one rule that makes a site or app easy, and the answer is not a click budget or a plea to be consistent. A page should be self-evident. A neighbor with no interest in the subject, and barely any skill with Back, should be able to say what it is. Cute names, company jargon, and controls that do not look clickable plant question marks. Each one is small. On a task someone repeats, they add up, and they pull attention off the job. Puzzles are fine when someone wants a puzzle. They are not fine when someone wants a closing time. A genuinely new or complicated thing often cannot be obvious at a glance. Then it has to be self-explanatory: layout, names, and a little careful text that take only a moment. The usual justification, that users will leave for a competitor, is only sometimes true. People endure a bad intranet, blame themselves, and wait out a slow bus. The stronger reason is that they will not study the page. They will glance. Design for that glance, and treat every avoidable question as a defect.

### Ch 2 — How We Really Use the Web

Teams write pages as if visitors will read them, learn the organization, and pick the best link. What usually happens is a glance, a scan, and a click on the first thing that seems close. Three facts follow. People scan, because they are on a task, most of the page is irrelevant to them, and scanning is a skill they already have. They notice words that match the task, their own interests, or a few hard-wired triggers, and they miss the rest. They satisfice. Herbert Simon's term, which Krug takes from watching experts under time pressure: the first reasonable option, checked quickly for disaster, beats a comparison of every alternative. On the web the penalty for a wrong guess is usually Back, the most-used button, so weighing options often does not pay. They muddle through. Few people read instructions. Many regular users cannot say what a browser is, and still get their work done with a wrong story about the tool. The mistake is designing for a careful reader who is not coming. Make the right guess recognizable at a scan, and make a wrong guess easy to undo.

### Ch 3 — Billboard Design 101

If people are moving at billboard speed, the page has to be built for a scan. Use conventions: where the logo sits, how a cart works, what a search icon means. Conventions started as someone's idea and became free instructions. Designers resist them because they were hired to be original, and awards rarely go to "best use of the usual." Invent only when the replacement is as clear as the convention or worth a small learning cost. Custom scrollbars are the caution: they throw away years of tuning. Build a visual hierarchy so the eye can rank what matters, group the page into obvious areas, and make clickable things look clickable. Then cut noise. Emphasis on everything is emphasis on nothing. Format the text people will scan: headings, short paragraphs, and lists, not a wall of prose. Documents such as news stories still get read, but even those readers alternate between reading and scanning. The trap is a clever layout that would work if anyone stopped. They will not. Spend originality on the content, and spend the chrome on patterns people already know.

### Ch 4 — Animal, Vegetable, or Mineral?

Teams treat click count as a quality metric and cap a path at three or five. What people feel is how hard each click is: how much thought, and how much doubt that the choice is right. A link with a clear target gives off what Pirolli and Card called information scent. An ambiguous category does not. Krug's rule of thumb is that three mindless clicks equal one that requires thought, with exceptions when the same path is repeated or each page is slow. The Twenty Questions opener works because, once you accept the premise, the answer takes no analysis. A manufacturer site that opens with "home or office?" does the opposite: the visitor guesses, waits, and then checks whether the guess was even the right room. Forms do this constantly. When a hard choice cannot be avoided, help has to be brief, placed at the moment of the choice, and hard to miss. A pile of instructions up front is not that. Do not shorten a path by merging it into one opaque decision. Keep each step mindless, and spend guidance only on the step that is not.

### Ch 5 — Omit Needless Words

Most of the words on a typical page will not be read, and their presence implies that someone ought to read them. Krug borrows Strunk and White and then overstates it on purpose: cut half the words, then cut half of what is left. The second cut is a push to be ruthless. The first lowers noise, lets the useful text stand out, and shortens the page so more of it is visible without scrolling. Two kinds of web writing are the usual waste. Happy talk welcomes the visitor and praises the site. If a small inner voice says "blah" while you read it, it is happy talk, and section fronts are where it breeds, filling a page that is really a list of links. Instructions are the other pile. People try to muddle through first, and a long direction will not be found when they finally look. Make the thing self-explanatory so the instructions can go. When a few words are truly required, cut them to the minimum. One survey in the chapter shrinks from about a hundred words to about thirty. Concision is not deleting facts the task needs. It is deleting text that competes with the task.

## Things you need to get right

### Ch 6 — Street Signs and Breadcrumbs

People leave a site when they cannot find their way, the same way they leave a store. Krug's picture is a trip through Sears for a chainsaw: department signs, then aisle signs, then the shelf, with a constant choice between browsing and asking. On the web, asking is the search box. Some people are search-dominant and some are link-dominant, and most switch with mood, hurry, and whether the site looks browsable. Web space has no felt scale and no sense of distance, so navigation has to carry what the building carried. Persistent navigation should keep the site identity, the sections, the utilities, and a way home on hand. Page names are street signs: large, in place, and matching the link that was clicked. A "you are here" mark fails when it is too subtle to see. Breadcrumbs show the path down and are worth it on a deep site, not as decoration on a shallow one. Tabs work because the physical metaphor is one of the few that people already understand. Search does not excuse a confusing hierarchy. Test navigation on real lower-level pages, not only on the home page.

### Ch 7 — The Big Bang Theory of Web Design

A home page is a stunt with one more constraint added at the last second. It has to show identity and mission, the site's hierarchy, search, teasers, deals, shortcuts, and often a way to register, and it has to do the abstract jobs too: help someone find what they came for, show them something they did not know to want, tell them where to start, and earn trust in one visit. Everyone wants a piece of that page because traffic follows what is promoted there, so the design fills until nothing is first. A tagline has to say what this site is and why it is not the next one. A motto that could sit on any company does not. Returning visitors need fast paths, and first-time visitors need an explanation, and those two needs fight for the same space. The failure mode is treating every stakeholder request as equal. Rank them by what a newcomer must understand in a moment, put that in front, and give the rest a place that does not shout. If the home page cannot say what the product is, later pages are asking people to navigate a building with no name on the door.

## Making sure you got them right

### Ch 8 — The Farmer and the Cowman Should Be Friends

Left alone, a web team reargues the same usability questions. Krug calls them religious debates: strong beliefs about things that cannot be settled by argument, and almost nobody changes position. Two forces make them likely. Everyone on the team is also a user, with likes and dislikes they project onto "most people," while admitting that a few odd souls differ. On top of that, jobs shape taste. Designers are rewarded by visual pleasure. Developers enjoy complexity and original mechanism. Each group has trouble imagining that the other feeling is normal. The debate wastes time and blocks a decision, and it is a poor way to learn what visitors will do. There is no universal answer to "does everyone like this control?" The useful question is whether this audience can do this task here. The way out is not a longer meeting. It is watching representative people try the thing, which turns a preference into evidence. Taste still matters for brand and craft. It does not settle a dispute about whether a label will be understood.

### Ch 9 — Usability Testing on 10 Cents a Day

Most testing arrives too late: a disaster check two weeks before launch, or a way to settle an argument about aesthetics. Testing often shows that the argument was about drapes in a room with no windows. A focus group is not a usability test. A group talks about opinions and past experience, which is useful early, when you are still deciding what to build. A usability test watches one person try to do a task, so you can see what the design obstructs. You cannot see your own site freshly after a few weeks on it. One participant early beats fifty at the end. The method Krug wants is a morning a month: three participants, then a debrief, then a short list of fixes before the next round. Three is not a sample and will not find everything. It will find enough serious problems to fill the month. A fixed morning happens. A test tied to a slipping milestone often does not. Call them participants. You are testing the site, not them. Do it yourself if you cannot hire a specialist. The procedure lives in his companion book. Facilitation still has to stay neutral, or you are demoing, not learning.

## Larger concerns and outside influences

### Ch 10 — Mobile: It's Not Just a City in Alabama Anymore

Phones changed where and how fast people use the web, and the principles did not change. If anything, people scan even less. What changed is the constraint: a small screen, touch instead of a cursor, and no hover. Design is constraints plus tradeoffs, and serious usability failures are usually a bad tradeoff, such as chopping a story into tiny pages that each reload. Mobile First is a good way to find what is essential. It is a bad theory of what people do while walking. Someone on a phone may be at a desk, and they still need the task. Do not solve the space problem by deleting the capability. Krug's durable advice, written while conventions were still unsettled, is to allow zoom, not to dump a deep link onto a mobile home page, and to offer the full site when the mobile version is a subset. Affordances have to stay visible. Flat visuals that remove every cue, and menus that existed only on hover, hide the action. Treat responsive layout as one design that has to carry the task at every size, not as a license to ship a thinner product.

### Ch 11 — Usability as Common Courtesy

Clarity is half of usability. The other half is whether the site behaves decently. Krug's picture is a reservoir of goodwill that starts when someone arrives and drops with every problem: hidden information, needless questions, a punishment for an error, help that cannot be found. His airline example is the morning of a possible strike, with nothing on the site about the only question ticket holders had. Whatever the internal reason, the silence spent the reservoir and dulled the brand the airline pays to polish. Goodwill also rises. Honest expectations, useful defaults, an easy way to undo, and help that is actually there put some back. The practical test is to list what the site does that a considerate person would not do to a guest, and to stop doing those things. This is not a substitute for hierarchy and labels. A clear site can still be rude, and a polite site can still be impossible to scan. Ask both questions: do they get it, and are we treating their time as if it mattered?

### Ch 12 — Accessibility and You

A site is not usable for an audience if people with disabilities are waved out of that audience. Krug's complaint is that teams know this and still fail a three-second check: enlarging the type. Statistics, and a single captions example, do not persuade the people who build the site. The reason that holds is that access changes what some people can do, such as reading a newspaper without waiting for someone else. Designers fear extra work and a design compromised for the majority. A validator is closer to a grammar checker than a spell checker: it finds missing alt text and then a pile of maybes. His short list starts with what already confuses everyone, because a disabled user has a harder time recovering. He points to Redish and Theofanos: screen-reader users scan with their ears and listen to the start of a link. Then do the obvious markup. Real headings, labels on fields, alt text, a skip link, keyboard access, contrast, and an accessible template. Do the list, and do not treat a clean automated report as a test with disabled users.

### Ch 13 — Guide for the Perplexed

The mail Krug answers is from someone who believes the book and cannot get time or backing to act on it. The field around them has been renamed. What was usability and information architecture now sits under user experience, with many specialties, more awareness, and less agreement about who does what. Calling the work UX does not matter if nobody is learning from users, testing whether people can finish tasks, and getting changes made. Return on investment and management vocabulary are legitimate arguments and hard to make stick. What he has seen work is getting a boss to watch one test in person. A highlight reel is the fallback, and a live session is a different experience from a recap. Do the first test without a budget, on a problem you can fix without a committee, such as a bad button name, and show the result. Testing a competitor is an easier room, because nobody's own work is on the table. Empathy belongs on management's constraints too, and the useful posture is sharing what you saw, not announcing that you have brought the truth. The book is not a checklist that replaces contact with users. Context decides which tradeoff matters.

## Enduring contribution and cautions

The book's enduring contribution is a vocabulary for the ordinary friction that makes interfaces harder than they need to be: ambiguity, weak hierarchy, poor information scent, needless words, and missing orientation. Its heuristics are excellent review prompts, but they are hypotheses rather than universal laws and should be tested with representative users, including disabled users, in realistic contexts. Modern use should also extend beyond page-centric websites to stateful applications, native mobile conventions, privacy and consent flows, internationalization, and design systems without losing Krug's central demand for obviousness.

## Why it belongs in Mithril

- **Usability:** supplies concrete review criteria for hierarchy, navigation, labels, affordances, content, mobile layouts, and recovery.
- **Evidence:** replaces internal preference debates with observation of representative users attempting realistic tasks.
- **Accessibility boundary:** clarifies that general ease of use and standards-based accessibility reinforce each other but are not interchangeable.
- **Restraint:** favors familiar conventions and reduced cognitive effort over novelty that makes users decode the interface.
