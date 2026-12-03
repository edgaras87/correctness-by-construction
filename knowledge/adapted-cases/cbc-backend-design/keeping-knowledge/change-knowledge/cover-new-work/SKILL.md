---
name: cover-new-work
description: Write this Backend Repo's own Adapted Case for work that no Kit Copy and no text of this Backend Repo covers, while the work is first done. Use when a piece of work begins and no Agent Skill or Agent Rule covers it.
---

# Cover New Work

Writes this Backend Repo's own Adapted Case for work nothing here covers: its Adapted Understanding Text and its Instruction Text. Each Defined Term here is defined in the Backend Kit's Defined Terms.

## When

- A piece of work begins, and no Agent Skill, Agent Rule or other text of this Backend Repo covers it.
- Propose it; the human decides.

## Stage 0 — Look for a home

1. Look for a Kit Copy, or a text of this Backend Repo's own, whose subject the work is.
2. If one covers the work but lacks a piece of it, that is a gap. Change that text, and stop here. A Kit Copy is changed as change-a-kit-copy says, with its Change Record.
3. If none covers the work, go on.

## Stage 1 — Choose the way

1. The human says what the work should do or be.
2. Find the ways it could be done, and recommend one. The human chooses.
3. Keep each other way, with the reason it was not chosen.

## Stage 2 — Write and work

1. Write the Adapted Case while the work is first done, never ahead of it:
   - its Adapted Understanding Text, at `.claude/understanding/<folder>/<name>.md`, in the folder of its subject, a new one when no folder there fits: what the work is for, the ways weighed with their reasons, and what is not known yet, each with the trigger that will test it;
   - its Instruction Text: an Agent Skill at `.claude/skills/<name>/SKILL.md` when its moment is an action; a Paths Rule at `.claude/rules/<name>.md` when its moment is a touched file.

   Name it by its act, a verb, and search for the name first: it repeats no name already here. Write it for this work, in its own terms. Make nothing general.
2. When the work shows it wrong, change it first, then go on. It says what is done now, not what was planned.
3. Each change is a commit of its own, its body saying what the work taught. It is an agent file, so it never shares a commit with the project's files, as the commit-messages Agent Skill says.

It is this Backend Repo's own, never a Kit Copy: `.claude/kit-version.md` does not list it, and change-a-kit-copy does not govern it.

## When it fails

When the work shows the Adapted Case wrong as a whole, drop it. The devlog says why, as a dead end, and what was tried stays in the history. Ask the human whether to start again from another way.

## What it sends

Nothing. The Adapted Case stays in this Backend Repo.
