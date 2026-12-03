# New knowledge, in CBC backend design

<!--
What it is: a Problem Domain Idea of CBC backend design, the Backend Repos' Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.2, The Problem Domain layer). Still a draft and a trial: practice changes it.
What it stands on: knowledge/backbone-ideas/new-knowledge.md, the Backbone Idea it is adapted from. It adapts that document, and never retells it.
What stands on it: the Backend Kit's Adapted Case for covering new work.
Its place in the repo: knowledge/problem-domain-ideas/cbc-backend-design/ (ADR-0084). It is kept in the Maintainer Repo, and never copied to a Backend Repo.
Its first sources, input and not rules: .claude/approaches-on-trial/approach-drafting.md, in git at 25bc4205, the copy the Backend Kit shipped: When it opens, its line on a delivered copy; Stage 3, its step 2, the line for a Backend Repo, its hand-over not taken (PLAN.md, the New knowledge Plan Step, decision 6).
How it is edited: a trial, as in the layers of knowledge: a section's rules close it, in a last paragraph marked Rules, and govern that section.
-->

This document is new knowledge in the Backend Repos' Problem Domain: what a Backend Repo writes for work no Kit Copy covers, and what it sends. How new knowledge is written is new knowledge's (`knowledge/backbone-ideas/new-knowledge.md`). The Backend Kit's Adapted Case for covering new work is written from this document.

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Adapted Understanding Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Copy Change | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Instruction Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Kit Copy | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. Its own Adapted Case

A Kit Copy comes first. A piece of new knowledge a Kit Copy lacks is a gap in it, and the Backend Repo makes a Copy Change (`knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §2, *Changing a Kit Copy*).

Work no Kit Copy and no text of its own covers gets the Backend Repo's own Adapted Case: an Adapted Understanding Text and its Instruction Texts, at layer 4, kept in the Backend Repo (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3.4, *The layer of a repo's work*). It is no Kit Copy: `.claude/kit-version.md` does not list it (`knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §2, *Changing a Kit Copy*, *Which file is a Kit Copy*).

**Rules:**

- A piece a Kit Copy lacks is a Copy Change to that Kit Copy.
- Work no text covers gets the Backend Repo's own Adapted Case, never listed as a Kit Copy.

## 3. What it sends

The Backend Repo sends nothing for its own Adapted Case. It stays in the Backend Repo. How the Maintainer Repo finds it, and takes it into its layers, is open in Change knowledge (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §6, *Open questions*, question 5).

**Rules:**

- A Backend Repo hands nothing over for its own Adapted Case.

## 4. Open questions

None is open now. A question joins this list when work meets one, and leaves it once its answer is in the text above.
