# Output Shapes, in CBC backend design

<!--
What it is: a Problem Domain Idea of CBC backend design, the Backend Repos' Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.2, The Problem Domain layer). Still a draft and a trial: practice changes it.
What it stands on: knowledge/backbone-ideas/output-shapes.md, the Backbone Idea it is adapted from. It adapts that document, and never retells it.
What stands on it: the Backend Kit's Adapted Case for Output Shapes, the shapes-lifecycle Agent Rule and its Adapted Understanding Text.
Its place in the repo: knowledge/problem-domain-ideas/cbc-backend-design/ (ADR-0084). It is kept in the Maintainer Repo, and never copied to a Backend Repo.
Its first sources, input and not rules:
- the shapes manual, docs/conventions/shapes/README.md, deleted on 2026-11-29, its last state in git at d53123af: The seats, both; §2.4, where trial evidence is kept; §3, its folder and its example; §4, but §4.1 and §4.3; §4.2's second paragraph (PLAN.md, the shapes manual's Plan Step, its part check);
- the Backend Kit's shapes-lifecycle Agent Rule, delivery/container/.claude/rules/shapes-lifecycle.md: §3, a delivered Output Shape changed; §4, an Output Shape naming work; §5, offering one back.
The reason for §4: an Output Shape the Backend Kit held was written from CBC Run 3's records, a Backend Repo when Backend Repos were called CBC Runs, and the next Backend Repo may build the same problem (the shapes manual, What this is made usable as, its second item, and §4.2; ADR-0052).
How it is edited: a trial, as in the layers of knowledge: a section's rules close it, in a last paragraph marked Rules, and govern that section.
-->

This document is Output Shapes in the Backend Repos' Problem Domain: where a Backend Repo keeps them, how they reach it from the Backend Kit, and how it offers its own. What an Output Shape is, and how a difference at the Plan Step Gate ends, are Output Shapes' (`knowledge/backbone-ideas/output-shapes.md`). The Backend Kit's Adapted Case for Output Shapes is written from this document.

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Kit Copy | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Kit Copy Change | `knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Kit Update | `knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Instruction Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Knowledge on Trial | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Output Shape | `knowledge/backbone-ideas/output-shapes.md` §1, *Its Defined Terms* |
| Plan Step Gate | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. Where a Backend Repo keeps them

A Backend Repo keeps its Output Shapes in one folder, which nothing loads (`knowledge/problem-domain-ideas/cbc-backend-design/agent-files-in-cbc-backend-design.md` §5, *Output Shapes*). Its Plan Step Gate sends the agent there when the Plan Step closes. The folder holds the Backend Kit Copies of the Backend Kit's Output Shapes and the Backend Repo's own, side by side.

**Rules:**

- The Backend Kit's Output Shapes and the Backend Repo's own share that one folder.

## 3. Output Shapes from the Backend Kit

An Output Shape the Backend Kit holds reaches a Backend Repo as a Backend Kit Copy, at birth and with every Backend Kit Update. It travels with what it shapes: a Backend Repo that receives no part of the Backend Kit for a kind of work never receives its Output Shape. A Backend Repo on another stack receives the Output Shapes of CBC design's records, and never one for a stack it does not use. How the Backend Kit is split into what a Backend Repo receives waits with its files (`TODO.md`, the item "Bring the Backend Kit's waiting files to Change's way"); today's split was the exchange manual's (`docs/conventions/exchange/` §3.4, *One group per file*, in git at `cd521300`).

When a difference at the Plan Step Gate ends with the Output Shape wrong, or with both moving, a Backend Kit Copy changes. It is a Backend Kit Copy Change like any other (`knowledge/problem-domain-ideas/cbc-backend-design/change-in-cbc-backend-design.md` §2, *Changing a Kit Copy*).

When an Output Shape comes to name a part only the work can produce, the Instruction Text that runs the work must ask for it (`knowledge/backbone-ideas/output-shapes.md` §5, *Read only after the work*). A check seen failing at the moment it should is such a part: it can only be known by looking at that moment. In a Backend Repo both are Backend Kit Copies, so when the Instruction Text does not ask, its change is a Backend Kit Copy Change too.

**Rules:**

- The Backend Kit's Output Shape reaches a Backend Repo with the part of the Backend Kit whose output it shapes.
- A change to a Backend Kit Copy of an Output Shape, or of the Instruction Text that must ask for a part it names, is a Backend Kit Copy Change.

## 4. The Backend Kit's illustrations

An Output Shape the Backend Kit holds carries its illustrations from the Backend Kit's own worked example, never from a Backend Repo's work. The next Backend Repo may build the same problem, and a Backend Repo's illustration is its answer.

**Rules:**

- The Backend Kit's Output Shape takes its illustrations from the Backend Kit's worked example, never from a Backend Repo.

## 5. A Backend Repo's own Output Shapes

A Backend Repo writes its own Output Shapes from its own outputs (`knowledge/backbone-ideas/output-shapes.md` §3, *How an Output Shape is written*). An Output Shape it wrote is Knowledge on Trial: a text's form, used before it is judged. It reaches the Maintainer Repo when it is handed over at the Backend Repo's close (`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §3.7, *The cases*), and the Maintainer Repo takes its skeleton and leaves its illustrations (`knowledge/backbone-ideas/output-shapes.md` §6, *Its two layers*). How Knowledge on Trial travels back is open in Change (`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §5, *Open questions*, question 5).

**Rules:**

- A Backend Repo's own Output Shape is Knowledge on Trial, handed over at its close.

## 6. Trial evidence

The Maintainer Repo keeps trial evidence of its own: outputs of earlier Backend Repos, kept so that a later one can be measured for independence. No Backend Repo is ever shown it. Which of what it keeps is trial evidence, and which could be an Output Shape, is not yet sorted (`temp/rewrite-map.md` §8, *Items from TODO*, its row on `docs/baselines/`).

**Rules:**

- No Backend Repo is shown the Maintainer Repo's trial evidence.

## 7. Open questions

None is answered by the text above. Each is answered when work reaches it: its answer goes into the text above, and the question leaves this list.

1. **The Backend Kit's split:** how the Backend Kit's Output Shapes are grouped once today's exchange manual is rewritten into the layers. Its trigger: that rewrite.
