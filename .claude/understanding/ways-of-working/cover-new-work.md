# Cover New Work, in this repo

<!--
What it is: the Adapted Understanding Text of this repo's own Adapted Case for covering new work, at layer 4 (knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md §3.4, The layer of a repo's work). It says why its Instruction Text is as it is.
What it stands on: knowledge/problem-domain-ideas/keeping-knowledge/new-knowledge-in-keeping-knowledge.md, and the Backbone Idea it is adapted from, knowledge/backbone-ideas/new-knowledge.md. It adapts them, and never retells them.
What stands on it: .claude/skills/cover-new-work/SKILL.md, its Instruction Text, an Agent Skill.
Its place in the repo: .claude/understanding/ (ADR-0084). It never loads; it is read when its Instruction Text changes.
Its first sources, input and not rules: .claude/approaches-on-trial/approach-drafting.md and .claude/approaches-on-trial/approach-evaluation.md, both deleted on 2026-12-02, their last state in git at 25bc4205 (PLAN.md, the New knowledge Plan Step, decisions 5 and 7).
-->

This text says why this repo covers new work the way its Agent Skill does. When a new text is written, how its way is chosen, and what it holds, and why, are new knowledge's (`knowledge/backbone-ideas/new-knowledge.md`).

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Adapted Understanding Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Agent Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Instruction Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Plan Step | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |

## 2. Why no trial

A text written here was once held on trial, and judged later by its own Agent Skill before it was placed. Three were judged, and each judging ended "kept on trial", none placed. So a new text is used as it is, and changed when the work shows it wrong, as every text is (`knowledge/backbone-ideas/new-knowledge.md` §2, *What new knowledge is*).

## 3. Why three places to write

This repo writes for its own work and for the Backend Repos', and some of what it learns is an idea before it is a way of working. So Stage 2 names three places, each as New knowledge, in keeping knowledge says (`knowledge/problem-domain-ideas/keeping-knowledge/new-knowledge-in-keeping-knowledge.md` §2, *Where it is written*). A piece is written where it holds from the start, not first here and moved later.

## 4. Why an Agent Skill

Its moment is an action: work begins that nothing covers. The Plan Step Form's opening asks whether the work is covered, and sends it here. A small TODO item, or a work item inside a Plan Step, has no such opening, and the Agent Skill's description catches it. Before, nothing caught such work (approach-drafting, *Not known yet*, its second question, at 25bc4205).

## 5. Open

None is open now. A question joins this list when work meets one, and leaves it once its answer is in the text above.
