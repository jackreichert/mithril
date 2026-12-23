---
title: The Design of Everyday Things — Revised and Expanded Edition
author: Donald A. Norman
year: 2013
category: Usability & Interaction Design
focus: signifiers, mapping, feedback, constraints, conceptual models, gulfs, slips and mistakes
---

# The Design of Everyday Things — Donald A. Norman (2013)

The revised and expanded edition of the 1988 book *The Psychology of Everyday Things*. Norman's claim is that when people cannot work a door, a stove, or a control, the failure is usually in the design of the object, not in the person. The 2013 edition corrects his own most-quoted term. An affordance is a possible action. A signifier is the perceivable cue that says where and how to act. The 1988 book used "affordance" for the cue, and the revision says that was the wrong word. Krug's books are the web heuristic and the test loop. This book is the model of action underneath them. Listed for the usability theme. Skill integration follows.

## Per-chapter summary

### Ch 1 — The Psychopathology of Everyday Things

Everyday objects become hard when the person cannot tell what actions are possible or what the thing is currently doing. Human-centered design starts from that observation rather than from the designer's model of the device. The fundamental vocabulary is affordances, signifiers, constraints, mappings, and feedback, plus a conceptual model the person can form. Added features add capability and add complexity. That paradox is why a control panel grows knobs until nobody knows which one to turn.

### Ch 2 — The Psychology of Everyday Actions

Action crosses two gulfs. The gulf of execution is the gap between a goal and the physical act that might achieve it. The gulf of evaluation is the gap between what the thing did and the person's ability to tell whether the goal was met. Norman breaks the crossing into seven stages: form the goal, plan, specify the action, perform it, perceive the new state, interpret it, and compare it with the goal. People blame themselves when a gulf is wide. The design failed to signal the action or the result, and the self-blame hides that.

### Ch 3 — Knowledge in the Head and in the World

People do not carry a complete precise model of most devices, and they do not need to when the world constrains the next action. Knowledge in the head is memory. Knowledge in the world is labels, arrangement, and constraints that make the right move discoverable. Demanding precision the person does not have, and providing no cue in the world, is a design that will be misremembered and then called user error. Put in the world what the person should not have to recall.

### Ch 4 — Knowing What to Do

Constraints shrink the set of actions the person has to consider. Norman distinguishes physical, cultural, semantic, and logical constraints. A convention is a cultural constraint, which is why a familiar control is easier than a novel one that affords the same action. Mapping is the relationship between a control and the thing it affects. Feedback, including sound, tells the person the action was taken. A forcing function makes the wrong action hard instead of merely discouraged.

### Ch 5 — Human Error? No, Bad Design

A slip is the right goal carried out wrong: a mode error, a capture error, an action that was similar to the one intended. A mistake is the wrong goal or the wrong plan, often because the conceptual model was wrong. Calling either one "human error" and stopping there names the person and leaves the design that made the slip likely. Design for error with constraints, undo, and defaults that are safe. Confirmations used on every step train people to click through them, so they stop being a check.

### Ch 6 — Design Thinking

The chapter is a process claim: observe the activity, generate ideas, prototype, and test, then do it again. Understanding the activity in the world is part of the work, because a task isolated in a lab drops the interruptions and the surrounding goals that change what people actually do. Iteration is the method. A specification written from the designer's model, never watched in use, is how the gulfs survive into the product. This is not Krug's session script. It is the reason a session exists.

### Ch 7 — Design in the World of Business

The principles fail in organizations that reward added features and punish delay. Featuritis widens both gulfs by giving people more controls and more states to interpret. Designers often do not meet users, and users do not meet the constraints of schedule and cost, so each side works from a partial model. Standardization can close a gulf by making one mapping the mapping everyone learns. Good design still loses when nobody with authority holds the line against one more feature. The chapter is about that organizational fact, not about a management method.

## Critiques worth knowing

- **The examples are things you can hold.** Doors, stoves, and switches carry the argument. Signifiers, mapping, feedback, and the two gulfs transfer to software. The stove story does not tell you how to shape an API or a page. Krug is the web-specific layer.
- **Use the 2013 words.** Calling a button an affordance is the usage Norman retired. The button affords pressing. The label, shape, and placement are signifiers. A review that says "affordance" for a label is using the edition he corrected.
- **It is not a test manual and it is not WCAG.** Norman explains why a person forms the wrong model. Krug supplies the observe-fix-retest loop. An interface can signify clearly and still fail contrast, keyboard, or name-role-value. Those findings stay with accessibility.
- **The seven stages are a lens, not a checklist to score.** Forcing a design through all seven labels produces a ritual. Use the gulfs: can the person tell what to do, and can they tell what happened?

## Why it belongs in Mithril

- **Usability:** supplies the model under Krug's "don't make me think": signifiers, mapping, feedback, constraints, and a conceptual model that matches the system image.
- **Error:** slips versus mistakes is the distinction a UI review needs before it writes "user error" as a cause.
- **Listed, not yet a skill rule.** `mithril-usability` is synthesized from Krug. This summary is the source for the Norman layer until that skill absorbs it.
