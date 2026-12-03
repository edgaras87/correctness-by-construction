---
name: cover-new-work
description: Write new knowledge for work that no Agent Skill, Agent Rule or other text here covers, while the work is first done, in the layer it holds for. Use when a Plan Step, a work item inside one, or a small TODO item begins and nothing covers its work.
---

# Cover New Work

Writes new knowledge for work nothing here covers. Where the Maintainer Repo writes it is New knowledge, in keeping knowledge (`knowledge/problem-domain-ideas/keeping-knowledge/new-knowledge-in-keeping-knowledge.md` §2, *Where it is written*).

Why each stage is so: `.claude/understanding/change-knowledge/cover-new-work.md`.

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
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Paths Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Plan Step | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## When

- A Plan Step opens, or a work item inside one, or a small TODO item comes due, and no Agent Skill, Agent Rule or other text here covers the work.
- Propose it; the human decides.

## Stage 0 — look for a home

1. Look for a text whose subject the work is: one of this repo's own Adapted Cases, an idea under `knowledge/`, or a file of the Backend Kit.
2. If one covers the work but lacks a piece of it, that is a gap. Change that text, and stop here.
3. Split what is left by subject, one piece each. A piece no text holds goes on.

## Stage 1 — choose the way

1. The human says what the work should do or be.
2. Find the ways it could be done, and recommend one. The human chooses.
3. Keep each other way, with the reason it was not chosen.

## Stage 2 — write and work

1. Write each piece where it holds, while the work is first done, never ahead of it:
   - **this repo's own work:** its own Adapted Case. Its Adapted Understanding Text goes in `.claude/understanding/<folder>/<name>.md`, in the folder of its subject (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3.5, *Where each layer is kept*): what the work is for, the ways weighed with their reasons, and what is not known yet, each with the trigger that will test it. Its Instruction Text goes where its kind loads: an Agent Skill in `.claude/skills/<name>/SKILL.md` when its moment is an action; a Paths Rule in `.claude/rules/<name>.md` when its moment is a touched file;
   - **the Backend Repos' work:** into the Backend Kit, after the Problem Domain Idea of CBC backend design above it;
   - **an idea with no way of working yet:** in the layer it holds for, under `knowledge/`.

   Name a new Agent Skill or Agent Rule by its act, a verb, and search for the name first. Write it for this work, in its own terms. Make nothing general.
2. If the work is a Plan Step, its Notes list the new text's stages, as the Plan Step Form says (`PLAN.md`, *The Plan Step Form*).
3. When the work shows the text wrong, change it first, then go on. It says what is done now, not what was planned.
4. Each change is a commit of its own, its body saying what the work taught, and naming the commit where the work showed it. A text in `.claude/` never shares a commit with a project file (`.claude/skills/commit-messages/SKILL.md`, *The agent's own files*).

## When it fails

When the work shows the text wrong as a whole, drop it. The devlog says why, as a dead end, and what was tried stays in the history. Ask the human whether to start again from another way.

## Gates

- No text here covered the work before the new one was written, or the gap was changed where it was.
- The human chose the way, and each way not chosen is written with its reason.
- Each new Adapted Understanding Text says what the work is for, the ways weighed, and what is not known yet.
- Each change the work forced is a commit of its own, its body saying what the work taught.
