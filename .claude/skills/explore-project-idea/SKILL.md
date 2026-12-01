---
name: explore-project-idea
description: Explore a project idea in an Exploration Repo of its own, before anything is built. Make the repo, work its brief on a local exploring branch, clean it onto main, and hand it to the birth. Use when the human brings a project idea to explore, or resumes, pauses or drops one.
disable-model-invocation: true
---

# Explore a project idea

A project idea is explored in its own repo, and decided on: build it, or drop it. Its brief is worked on `exploring`, and main takes it once, clean. The birth comes after, and is not this Agent Skill's.

Why each stage is so: `.claude/understanding/explore-project-idea.md`. This Agent Skill is on trial (§6 there): when the work shows a stage wrong, change it first, in a commit of its own, then go on.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| CBC Framing | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| Exploration Repo | `.claude/understanding/explore-project-idea.md` §1, *Its Defined Terms* |
| Falsifiable Promise | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| Hygiene Base | `knowledge/backbone-ideas/repo-hygiene.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |

## Stage 1 — make the repo

1. **Hear the project idea** as the human tells it. The human decides it is worth a repo, and names it.
2. **Make the repo** at `~/IdeaProjects/<name>`, with `git init -b main`.
3. **Make the first commit** on main: the Hygiene Base's three files, copied from `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/repo-hygiene/`, and nothing else. Main holds nothing more until Stage 3.
4. **Cut `exploring`** from main, and commit the brief on it: `BRIEF.md`, holding the project idea in the human's words.
5. **Write its register row** in `ARCHITECTURE.md` §2.5's table, in the Maintainer Repo: its name, where it lives, and the state *exploring*. Commit it there.

## Stage 2 — explore

1. **Settle the business first** in `BRIEF.md`, on `exploring`, at the human's pace, under `## The business`:
   - what the business does;
   - who wants it built;
   - what it needs;
   - its goal.
2. **Then work the rest of the brief** on top of it, under `## The project`:
   - the project idea;
   - who it is for;
   - their problem;
   - whether it is worth building, and why;
   - what building it needs;
   - what can go wrong;
   - what is in and out;
   - what kind of project it is.

   When the business changes, read the rest again. The brief sets no Falsifiable Promise.
3. **The human decides each include and exclude.** Draft on the human's word; the human's version is what stays. Write each with its why.
4. **Bring in nothing from the Maintainer Repo** unless the human says so: no understanding text, no other Backend Repo's findings.
5. **Commit on `exploring`** as the work needs. Never rewrite it.
6. **On a pause or a drop,** set the register row's state to *paused* or *dropped*, on the human's word. A dropped Exploration Repo stays on disk.

## Stage 3 — clean up and move main

On the human's word that the brief is finished:

1. **Write the lessons first:** each dead end and each rejected option, with its why, in what main will keep.
2. **Build a clean branch** from main, beside `exploring`, holding the finished brief in one commit. Never rewrite `exploring`.
3. **Move main once,** by fast-forward to the clean branch's tip, after the human approves it.
4. **Delete the clean branch.** Keep `exploring` local, never pushed.
5. **Set the register row's state** to *brief done*.

## Stage 4 — hand over to the birth

Stop. The Exploration Repo waits, its brief on main, for the birth. A project idea no kit fits waits until one does; the Backend Kit is the only kit.

## Gates

- The Exploration Repo's first commit holds the Hygiene Base alone, on main, and main held nothing more before Stage 3.
- Each include and exclude in the brief carries its why.
- Each dead end and rejected option is on main, with its why.
- `exploring` was never rewritten, and was never pushed.
- The register row's state matches the Exploration Repo.

## What this does not do

- It births nothing: the Backend Repo is born after Stage 4, by its own way.
- It sets no Falsifiable Promise. CBC Framing does, after the birth.
- It chooses no kit.

---

## Decisions

- ADR-0084 — this repo's own Adapted Cases kept whole in `.claude/`
