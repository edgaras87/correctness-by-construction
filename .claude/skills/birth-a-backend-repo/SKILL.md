---
name: birth-a-backend-repo
description: Birth a Backend Repo from an Exploration Repo whose brief is done. Deliver the whole Backend Kit at one Kit Version onto its main, check the delivery against the Backend Kit, write its Repo Register row, and give the prompt for its first session. Use when the human names an Exploration Repo to birth.
disable-model-invocation: true
---

# Birth a Backend Repo

A birth gives an Exploration Repo the whole Backend Kit at one Kit Version, and it becomes a Backend Repo. What a birth delivers, writes and leaves out is Change knowledge's: for any Backend Repo, in keeping knowledge (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §4, *A birth*); what the Backend Kit adds, in CBC backend design (`knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §4, *A birth*). It decides nothing that needs judgment. The Backend Repo's agent finishes it, in its Step 0.

Why each stage is so: `.claude/understanding/change-knowledge/birth-a-backend-repo.md`. This Agent Skill is on trial (§7 there): when the work shows a stage wrong, change it first, in a commit of its own, then go on.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Entry File | `knowledge/backbone-ideas/how-an-agent-works.md` §1, *Its Defined Terms* |
| Exploration Repo | `.claude/understanding/change-knowledge/explore-project-idea.md` §1, *Its Defined Terms* |
| Hygiene Base | `knowledge/backbone-ideas/repo-hygiene.md` §1, *Its Defined Terms* |
| Kit Copy | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Kit Version | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Output Shape | `knowledge/backbone-ideas/output-shapes.md` §1, *Its Defined Terms* |
| Plan Step | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |
| Record Stub | `knowledge/problem-domain-ideas/cbc-backend-design/records-in-cbc-backend-design.md` §1, *Its Defined Terms* |
| Repo Register | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |

## Stage 1 — check before anything moves

1. **The human names the Exploration Repo.** Its row in `ARCHITECTURE.md` §2.5's table reads *brief done*.
2. **Check the Backend Kit fits.** Read the brief's part on what kind of project it is. The Backend Kit is the only kit, and fits a backend. If the brief says another kind, say so, and stop.
3. **Check the Exploration Repo.** Its tree is clean, on main. Main holds the Hygiene Base and `BRIEF.md`, and nothing else. Its three hygiene files equal the Backend Kit's, by `cmp`. If anything differs, say what, and stop.
4. **Fix the Kit Version.** The Maintainer Repo's tree is clean. Its `HEAD` is the Kit Version, by its full hash, and is on main or on a branch that reaches main by fast-forward.

## Stage 2 — deliver

Every file comes from the Maintainer Repo at the Kit Version, never from its working tree: `git show <Kit Version>:<file here>`.

1. **Copy by the rows** of `knowledge/adapted-cases/cbc-backend-design/kit-files.md`. Each row marked Kit Copy or the Backend Repo's own lands at the path its row gives, byte for byte. Two rows are not copied: the three hygiene files, already on main; and the playbook, whose Plan Steps are filled in, step 2.
2. **Fill only what needs no judgment:**
   - the birth date, today's, in the first ADR's `Date:` and the devlog's first heading;
   - the repo's name, in place of `<working-name>` in the Entry File and `README.md`, and of `<project name>` in `PLAN.md`;
   - `PLAN.md`'s Plan Steps: between its two STEPS markers, the playbook at the Kit Version from `## The Plan Step Form` down, the markers kept; and its "Steps from:" line naming the playbook at the Kit Version.
3. **Write `.claude/kit-version.md`:** `Kit Version: <full hash>`, then under `Kit Copies:` the landing path of every row marked Kit Copy, one to a line.
4. **Show the human what landed,** and commit it on main, on the human's word, in two commits, project paths first:
   - `chore: birth — the Backend Kit's records and concept, Kit Version <short hash>`, every path outside `.claude/`;
   - `chore(agent): birth — the Backend Kit's agent files, Kit Version <short hash>`, everything under `.claude/`. This commit is the start.

## Stage 3 — check the delivery

The check trusts nothing Stage 2 did. It reads the Backend Kit at the Kit Version again.

1. **Each row's file:** a Kit Copy, and a file of the Backend Repo's own not filled, equals its file at the Kit Version, by `git show` and `cmp`. A filled file differs only in the lines step 2 filled, by `diff`.
2. **Nothing missing, nothing extra:** the files on main are the rows' landing paths, `BRIEF.md`, the Hygiene Base and `.claude/kit-version.md`, by `git ls-files`.
3. **The list of Kit Copies:** `.claude/kit-version.md` names the Kit Version by its full hash, and lists every row marked Kit Copy, no more.
4. **What it leaves out:** no Kit Copy ends in a *Decisions* footer, and no Record Stub holds an entry of the Maintainer Repo's own.
5. **The brief untouched:** `BRIEF.md` is unchanged since the brief's commit, and `exploring` still has the same tip.
6. **Show the human what it found.** The human gives the word before Stage 4.

## Stage 4 — register

On the human's word, the row in `ARCHITECTURE.md` §2.5's table changes: its kind becomes Backend Repo, and its *settled snapshot* the start's commit, by its full hash. The name stays.

## Stage 5 — start the agent

The human opens a fresh session in the Backend Repo, never in the Maintainer Repo, and gives it this prompt, nothing more:

```text
This repo was born from the Backend Kit of correctness-by-construction,
at the Kit Version .claude/kit-version.md names. Its main holds the
repo hygiene files, the Project Brief in BRIEF.md, and the birth's two
commits: everything the Backend Kit delivered, as it arrived. The
second of them is the start. Every change after it is this repo's own.

Your task is to finish the birth: PLAN's Step 0, Bootstrap. Read the
whole repository first, every file and every commit, except
.claude/shapes/. An Output Shape is read at a Plan Step Gate, never
before the work it judges. Then do Step 0 the way PLAN and the
delivered Agent Skills and Agent Rules say. CBC Framing, Step 1, opens
on BRIEF.md after Step 0 closes.

I am the reviewer the commit-plan Agent Skill names, and the work
moves at my pace. Stage the plan and ask for my approval before
committing it. Then go one commit at a time: stage it, show me what
changed, and commit only on my word.

Work only within this repository. The repo the delivery came from is
not yours to read.
```

## Gates

- The Backend Kit fit the brief, and the Exploration Repo's main held only the Hygiene Base and `BRIEF.md` before the birth.
- Every file came from the Maintainer Repo at one Kit Version, and the Stage 3 check found each equal, nothing missing and nothing extra.
- Only the birth date, the repo's name and `PLAN.md`'s Plan Steps were filled.
- The start is the second of the birth's two commits, and neither commit mixes `.claude/` with other paths.
- The Repo Register row names the start as the *settled snapshot*.
- The first session was given the prompt above, and nothing more.

## What this does not do

- It does not finish the birth. The Backend Repo's agent does, in its Step 0.
- It births no repo into a new, empty folder: only one grown from an Exploration Repo.
- It delivers no part of the Backend Kit: always the whole.

---

## Decisions

- ADR-0084 — this repo's own Adapted Cases kept whole in `.claude/`
