# Plain writing, in CBC backend design

<!--
What it is: a Problem Domain Idea of CBC backend design, the Backend Repos' Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.2, The Problem Domain layer). Still a draft and a trial: practice changes it.
What it stands on: knowledge/backbone-ideas/plain-writing.md, the Backbone Idea it is adapted from. It adapts that document, and never retells it.
What stands on it: the Backend Kit's Adapted Case for plain writing.
Its place in the repo: knowledge/problem-domain-ideas/cbc-backend-design/ (ADR-0084). It is kept in the Maintainer Repo, and never copied to a Backend Repo.
Its first sources, input and not rules:
- the writing manual, docs/conventions/writing/README.md, deleted on 2026-11-28, its last state in git at d8b465fe: The seats, the CBC Run's half; §2, rule 6, a number local to one record;
- the Backend Kit's writing Agent Rule, delivery/container/.claude/rules/writing.md: its rule 6, "SLICE-1 GUARANTEE-3".
The decisions behind them: ADR-0053.
How it is edited: a trial, as in the layers of knowledge: a section's rules close it, in a last paragraph marked Rules, and govern that section.
-->

This document is plain writing in the Backend Repos' Problem Domain, CBC backend design: what the rules reach in a Backend Repo, and which of its numbers carry their owner. How a text is written so that it can be read once is plain writing's (`knowledge/backbone-ideas/plain-writing.md`). The Backend Kit's Adapted Case for plain writing is written from this document.

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. What the rules reach

A Backend Repo writes text beside its code: its chat, its records, its commits, and the comments in its code. The rules reach all of it from the Backend Repo's birth.

**Rules:**

- A Backend Repo writes every text under the rules from its birth.

## 3. Numbers that carry their owner

A Backend Repo names its pieces of work by numbers, such as KILL-5, SLICE-1 and ADR-0014. Each is unique in the repo, so it stands bare. A slice's record numbers its guarantees from 1, so GUARANTEE-3 stands in every slice's record. Outside its record, it means nothing on its own (`knowledge/backbone-ideas/plain-writing.md` §4, *Why each rule*, item 6).

**Rules:**

- A KILL, SLICE or ADR number stands bare.
- A GUARANTEE number outside its slice's record carries its slice: "SLICE-1 GUARANTEE-3", never a bare "GUARANTEE-3".

## 4. Open questions

None is open now. A question joins this list when work meets one, and leaves it once its answer is in the text above.
