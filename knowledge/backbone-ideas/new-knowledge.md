# New knowledge

<!--
What it is: a Backbone Idea, bound to no Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.1, The Backbone Idea layer).
Its place in the repo: knowledge/backbone-ideas/ (ADR-0084).
Why it is an idea of its own: both Problem Domains work by it (temp/rewrite-map.md §10, Shared questions, QUESTION-7, in git at 2cb32800; PLAN.md, the New knowledge Plan Step, decision 1).
Its first sources, input and not rules: .claude/approaches-on-trial/approach-drafting.md, in git at 25bc4205: its opening; What it is for; When it opens; Stage 1, steps 1 to 3; Stage 2; its section on a failed draft; Not known yet, its third question. .claude/approaches-on-trial/approach-evaluation.md, in git at 25bc4205: Stages 2 and 3. knowledge/backbone-ideas/layers-of-knowledge.md §1, at 25bc4205: the three kinds its definitions gave new knowledge used before it is judged. The decisions behind them: ADR-0056; ADR-0058.
The cases behind §4 and §5, seen in a Problem Domain's work: twice a way of working was written as a draft during its first use and changed as the work went, and came out as it worked: CBC Run 3's retrospective and its apply step, 2026-10-16, and the Maintainer Repo's placing into an Idea Model, 2026-10-28, its draft corrected once, in its own commit (approach-drafting, Uses, at 25bc4205). The case behind §3: the redesign of the conventions manual, 2026-10-19, closed as three pieces, each into a home that already existed (approach-evaluation, Uses, at 25bc4205).
Why no text here is held on trial: three ways of working were judged as trials, and each judging ended "kept on trial", none placed (approach-evaluation, Uses, at 25bc4205). Change knowledge's arrows already correct every text and raise what holds (PLAN.md, the New knowledge Plan Step, decision 1).
What stands on it: its Problem Domain Ideas, one for each Problem Domain. Each points here, and never retells it. Agent files names it for work no Agent Skill or Agent Rule covers (knowledge/backbone-ideas/agent-files.md §7, Agent Skills and Agent Rules).
How it is edited:
- It gives no example from one Problem Domain's work.
- It names no file that carries its rules to the agent: that is each Adapted Case's.
- A trial, as in the layers of knowledge: a section's rules close it, in a last paragraph marked Rules, and govern that section.
-->

This document says how new knowledge is written: when a new text is written, how its way is chosen, and what it holds. How knowledge enters the layers and moves between them is Change knowledge's (`knowledge/backbone-ideas/change-knowledge.md` §3, *How the layers fill*, and §4, *The arrows*). It names no Problem Domain: each Problem Domain Idea adapted from it says where its own repos write new knowledge.

Its neighbours: a text that exists and does not fit the work is changed by Change knowledge's arrow *fit*, never written new (`knowledge/backbone-ideas/change-knowledge.md` §4, *The arrows*). How a text is worded is plain writing's (`knowledge/backbone-ideas/plain-writing.md`).

## 1. Its Defined Terms

None of its own.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Adapted Understanding Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Agent Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Backbone Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Instruction Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Output Shape | `knowledge/backbone-ideas/output-shapes.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. What new knowledge is

New knowledge is knowledge no text holds yet. It is of three kinds: a way of working, an understanding, or the form of a kind of output. It most often starts in work: work begins that no Agent Skill or Agent Rule covers. It can also start as an idea to test, or come from the human.

A new text is used as soon as it is written. Like every text, it is corrected when the work shows it wrong, and what it teaches goes up as far as it holds (`knowledge/backbone-ideas/change-knowledge.md` §4, *The arrows*, the arrows *fit* and *lesson*).

**Rules:**

- A new text is used once written.

## 3. An existing home first

What the work brings is split into pieces, one subject each. Each piece goes into the text whose subject it is. A new text is written only for a piece no text holds.

A piece that an existing text lacks is a gap in that text. The text is changed, by the arrow *fit*, and nothing new is written.

**Rules:**

- Each piece is placed by its subject, in a text that exists before a new one.
- A gap in a text is changed in that text.

## 4. Writing during the work

A new text is written while the work is first done, not before. A text written before the work describes a guess. One written during it keeps the way as it worked.

When the work shows the text wrong, the text is changed first, and the work goes on. So it always says what is done now, not what was planned. What is not known yet is written as open, with the trigger that tests it (`knowledge/backbone-ideas/change-knowledge.md` §3, *How the layers fill*, its **Rules**).

**Rules:**

- A new text is written while its work is first done, never ahead of it.
- When the work shows it wrong, it is changed before the work goes on.

## 5. Choosing the way

The human says what the work should do or be. The ways it could be done are found, and one is recommended. The human chooses. Each other way is kept, with the reason it was not chosen.

**Rules:**

- The human chooses the way.
- Each way not chosen is kept with its reason.

## 6. What a new text holds

A new way of working is an Adapted Case. Its Adapted Understanding Text holds what the work is for, the ways weighed and what is not known yet. Its Instruction Texts hold the work's steps, in order. A new form of output is an Output Shape (`knowledge/backbone-ideas/output-shapes.md`). A new understanding with no way of working yet is written in the layer it holds for (`knowledge/backbone-ideas/change-knowledge.md` §3, *How the layers fill*).

A new text is written for its work, in its own terms. Nothing is made general yet: what is general shows only once the work is done, and goes up by the arrow *lesson* (`knowledge/backbone-ideas/change-knowledge.md` §4, *The arrows*).

**Rules:**

- A new way of working is written as an Adapted Case: its understanding, and its steps.
- A new text names its own work, and is made general only by a lesson.
- A new text's name says its subject: a search for the name finds the text, not other uses of the word.

## 7. A text that fails

A new text the work shows to be wrong as a whole is dropped. Why it failed is recorded. What was tried stays in the history. The human is asked whether to start again from another way.

**Rules:**

- A failed text is dropped, with why, and the human decides whether another way is tried.

## 8. Open questions

None is answered by the text above. Each is answered when work reaches it: its answer goes into the text above, and the question leaves this list.

1. **What a new way of working's understanding holds:** what the work is for, the ways weighed and what is not known yet (§6). Is that enough? Its trigger: the first new text that needs another part.
