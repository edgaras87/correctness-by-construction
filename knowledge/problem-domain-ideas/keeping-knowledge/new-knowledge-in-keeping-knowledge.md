# New knowledge, in keeping knowledge

<!--
What it is: a Problem Domain Idea of keeping knowledge, the Maintainer Repo's Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.2, The Problem Domain layer). Still a draft and a trial: practice changes it.
What it stands on: knowledge/backbone-ideas/new-knowledge.md, the Backbone Idea it is adapted from. It adapts that document, and never retells it.
What stands on it: this repo's own Adapted Case for covering new work.
Its place in the repo: knowledge/problem-domain-ideas/keeping-knowledge/ (ADR-0084).
Its first sources, input and not rules: .claude/approaches-on-trial/approach-drafting.md, in git at 25bc4205: When it opens; Stage 3, its step 2, the line for the Maintainer Repo. .claude/approaches-on-trial/approach-evaluation.md, in git at 25bc4205: its opening, the Maintainer Repo's alone (PLAN.md, the New knowledge Plan Step, decisions 1 and 7).
How it is edited: a trial, as in the layers of knowledge: a section's rules close it, in a last paragraph marked Rules, and govern that section.
-->

This document is new knowledge in the Maintainer Repo's Problem Domain, keeping knowledge: where the Maintainer Repo writes it, and what it does with a Backend Repo's own. How new knowledge is written is new knowledge's (`knowledge/backbone-ideas/new-knowledge.md`).

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Agent Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Copy Change | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Kit Copy | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Look for Lessons | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. Where it is written

The Maintainer Repo writes new knowledge into the layer it holds for (`knowledge/backbone-ideas/change-knowledge.md` §3, *How the layers fill*). Two cases are its own:

- **Its own work:** new knowledge for work no Agent Skill or Agent Rule of its own covers is its own Adapted Case, at layer 4, kept whole in `.claude/` (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3.4, *The layer of a repo's work*, and §3.5, *Where each layer is kept*).
- **The Backend Repos' work:** new knowledge the Backend Kit lacks is written in layer 3, in the Backend Kit, from a Problem Domain Idea of CBC backend design.

**Rules:**

- New knowledge for the Maintainer Repo's own work is its own Adapted Case, in `.claude/`.
- New knowledge for the Backend Repos is written in the Backend Kit.

## 3. A Backend Repo's own

A Backend Repo writes its own Adapted Case for work no Kit Copy covers (`knowledge/problem-domain-ideas/cbc-backend-design/new-knowledge-in-cbc-backend-design.md` §2, *Its own Adapted Case*). It is no Kit Copy, so a Look for Lessons does not read it as a Copy Change (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §3.2, *Read Copy Changes*). How the Maintainer Repo finds it and takes it into its layers is open in Change knowledge (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §6, *Open questions*, question 5).

## 4. Open questions

None is open now. A question joins this list when work meets one, and leaves it once its answer is in the text above.
