# Defined Terms

<!--
What it is: a Backbone Idea, bound to no Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.1, The Backbone Idea layer).
Its place in the repo: knowledge/backbone-ideas/ (ADR-0084).
Why it is an idea of its own: ADR-0085.
Its first sources, input and not rules:
- temp/common-ground/common-ground-problem.md, Defined Terms, the rules its own Defined Terms follow;
- writing rule 9 (docs/conventions/writing/ §2, Why each rule, rule 9, deleted on 2026-11-28, its last state in git at d8b465fe);
- the TODO item "Decide which names go in the glossary", closed on 2026-11-23 by the Defined Terms texts, its last state in git.
What stands on it: knowledge/problem-domain-ideas/keeping-knowledge/defined-terms-in-keeping-knowledge.md, its Problem Domain Idea of keeping knowledge, and knowledge/problem-domain-ideas/cbc-backend-design/defined-terms-in-cbc-backend-design.md, its Problem Domain Idea of CBC backend design. Each Problem Domain Idea points here, and never retells it.
How it is edited:
- It gives no example from one Problem Domain's work.
- A trial, as in the layers of knowledge: a section's rules close it, in a last paragraph marked Rules, and govern that section.
-->

This document says what a Defined Term is, and what keeps its meaning exact wherever it is read. It names no Problem Domain: each Problem Domain Idea adapted from it says how its texts mark, define and share their Defined Terms.

## 1. Its Defined Terms

- **Defined Term:** a word, or words, given an exact meaning that plain English does not give them, and written so a reader tells it apart from plain words at every use, before reading its definition.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Backbone Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. Why it is marked

A reader meets a word and takes it as English, unless something shows it is not. A meaning held only in the writer's head is read as English, and drifts. So a Defined Term is marked, and its meaning is written down. Plain words then stay free to mean what English means.

**Rules:**

- A Defined Term is coined only when plain words cannot say the thing.
- It is written exactly the same at every use. A changed word is read as another thing.

## 3. One meaning per Defined Term

A reader who meets one Defined Term with two meanings merges them into one, and cannot tell which was meant. A reader who meets two Defined Terms for one thing takes them as two things.

**Rules:**

- One Defined Term has one meaning, and one meaning has one Defined Term. A short form of a Defined Term counts as a Defined Term here: it never shares its words with another.
- Before a new Defined Term is defined, it is checked against those already defined, where its texts may be read together.

## 4. Where it is defined

A definition written in two texts drifts: one is changed, and the other is not. A reader of the other then holds the old meaning.

**Rules:**

- A Defined Term is defined in one text. Every other text that uses it points there, and never retells the definition.
- A Defined Term is defined at the highest layer it holds, as a lesson goes as high as it is true (`knowledge/backbone-ideas/change-knowledge.md` §3, *How the layers fill*). One every Problem Domain shares is defined here. One several Problem Domains share, but not all, is defined in one of their adaptations, and the others borrow it from there.
- A definition names what it builds on by its Defined Term, never by where it stands in the text, such as "the same idea" or "the two".

## 5. Plain words

A plain word may be given a narrow sense in a set of texts, such as "the user" for one kind of person. A reader takes it as English, and the narrow sense passes unseen into other texts read with it.

**Rules:**

- A plain word kept in a narrow sense is written down with that sense, where its Defined Terms are defined.
- Such words are kept as few as can be.

## 6. Open questions

None is open now. A question joins this list when work meets one, and leaves it once its answer is in the text above.
