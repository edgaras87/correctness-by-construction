# The architecture, in this repo

<!--
What it is: the Adapted Understanding Text of this repo's own Adapted Case for its architecture, at layer 4 (knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md §3.4, The layer of a repo's work). It says why its Instruction Text is as it is.
What it stands on: knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md, the Problem Domain Idea it is written from. It adapts that text, and never retells it.
What stands on it: its Instruction Text, the header comment and the parts of ARCHITECTURE.md.
Its place in the repo: .claude/understanding/ (ADR-0084). It never loads; it is read when its Instruction Text changes.
Its first sources, input and not rules: the project-recording manual, docs/conventions/project-recording/README.md, deleted on 2026-11-27, its last state in git at 3bb95746: The seats, its item 5; ADR-0044; ADR-0068.
-->

This text says who reads each part of this repo's architecture, and when. A part no one reads goes (`knowledge/backbone-ideas/records.md` §10, *The architecture*), so each part names its reader.

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Adapted Understanding Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Defined Term | `knowledge/backbone-ideas/defined-terms.md` §1, *Its Defined Terms* |
| Instruction Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. Its parts and their readers

| Part | What it holds | Who reads it, and when |
|---|---|---|
| *Overview* | the repo in one view | a newcomer, after the README |
| *What is kept here* | the concept and the ideas, each by where it is kept | a newcomer, for where the understanding is |
| *The Backend Kit and its repos* | what the Backend Kit holds, by part; the table of repos, each by both its names | whoever changes the Backend Kit, for what it holds; the explore-project-idea Agent Skill, which writes a repo's row; anyone looking for a repo |
| *What must stay true* | each rule, where it is stated and what holds it | the reviewer, at commit review |
| *Codemap* | where each thing lives | anyone looking |

**Rules:**

- A new part names its reader when it is added.
- A part whose reader no longer reads it goes.
- The words the architecture uses are Defined Terms, each defined at its home, never a part of it.
- A line found wrong and not fixed at once is a known issue in `TODO.md` until it is.

## 3. Open

None now. A point joins this list when work meets one.
