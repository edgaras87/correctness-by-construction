# Commit messages, in CBC backend design

<!--
What it is: a Problem Domain Idea of CBC backend design, the Backend Repos' Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.2, The Problem Domain layer). Still a draft and a trial: practice changes it.
What it stands on: knowledge/backbone-ideas/commit-messages.md, the Backbone Idea it is adapted from. It adapts that document, and never retells it.
What stands on it: the Backend Kit's Adapted Case for commit messages.
Its place in the repo: knowledge/problem-domain-ideas/cbc-backend-design/ (ADR-0084). It is kept in the Maintainer Repo, and never copied to a Backend Repo.
Its first sources, input and not rules:
- the commit-messages manual, docs/conventions/commit-messages/README.md, deleted on 2026-11-27, its last state in git at 47007e1b: The seats;
- the Backend Kit's commit-messages Agent Skill, delivery/container/.claude/skills/commit-messages/SKILL.md, its last state there in git at 44ccf63a: its Types, and the scope once a repo has more than one area;
- the stop at each commit, held in a Backend Repo on its text alone: the same manual's What it is for, CBC Run 3's commits held by the stop; ADR-0038, 1f, the permission gate CBC Run 3 declined.
How it is edited: a trial, as in the layers of knowledge: a section's rules close it, in a last paragraph marked Rules, and govern that section.
-->

This document is commit messages in the Backend Repos' Problem Domain: which part of a subject carries the signal in a repo that builds software. How a commit is written is commit messages' (`knowledge/backbone-ideas/commit-messages.md`). The Backend Kit's Adapted Case for commit messages is written from this document.

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. The type carries the signal

A Backend Repo builds software. Its changes differ in kind: a new capability, a fix, a restructuring, a test, a build change. So the type carries the signal, as commit messages has it (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*), and a release tool derives the version from the types: `feat` a minor version, `fix` a patch, a breaking change a major one.

A scope names the module or area the commit touches. A repo with one area has nothing to name.

**Rules:**

- The type names the kind of change. A change to text only, the records included, is `docs`.
- A scope names the module or area touched, once the repo has more than one.

## 3. Open questions

None is open now. A question joins this list when work meets one, and leaves it once its answer is in the text above.
