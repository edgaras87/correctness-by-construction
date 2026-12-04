# Birth a Backend Repo, in this repo

<!--
What it is: the Adapted Understanding Text of this repo's own Adapted Case for making a birth, at layer 4 (knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md §3.4, The layer of a repo's work). It says why its Instruction Text is as it is.
What it stands on: knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md §4, A birth, the part it is written from, and knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md §4, A birth, for what the Backend Kit adds. It adapts them, and never retells them.
What stands on it: .claude/skills/birth-a-backend-repo/SKILL.md, its Instruction Text, an Agent Skill.
Its place in the repo: .claude/understanding/change-knowledge/ (ADR-0084, ADR-0097). It never loads; it is read when its Instruction Text changes.
Its first sources, input and not rules: delivery/installs/pure-seed.md, its steps and its known faults; temp/common-ground/between-repos-simulation.md §5.1, Birth of a System Repo; the birth Approaches on Trial of CBC Runs 5 and 6, each repo's .claude/approaches-on-trial/birth.md; PLAN.md's Plan Step "The birth of `prepaid-balance`", its decisions.
-->

This text says why the Maintainer Repo makes a birth the way its Agent Skill does. What a birth delivers, writes and leaves out, and why, are in Change knowledge: for any Backend Repo, in keeping knowledge (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §4, *A birth*); what the Backend Kit adds, in CBC backend design (`knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §4, *A birth*).

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Adapted Understanding Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| CBC Run | `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md` |
| Exploration Repo | `.claude/understanding/change-knowledge/explore-project-idea.md` §1, *Its Defined Terms* |
| Instruction Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Kit Copy | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Kit Update | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Kit Version | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Look for Lessons | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Plan Step | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |
| Repo Register | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |

## 2. What it is for

It gives an Exploration Repo the whole Backend Kit at one Kit Version. The files reach the repo's main above the brief, by fast-forward, with agent files and project files in separate commits. The delivery is checked against the Backend Kit's list of its files. Then the Repo Register row is written, and the prompt for the first session is ready. It decides nothing that needs judgment.

It replaces the Pure Seed, `delivery/installs/pure-seed.md`, which birthed the CBC Runs. It takes the Pure Seed's steps, never its idea: the Pure Seed left main at a hygiene commit and the delivery on a branch never merged.

## 3. Why its stages are as they are

1. **A check before anything moves.** A birth into a repo that is not as expected would mix the delivery with something nobody judged. So the brief, the repo and the Kit Version are checked first. The Backend Kit is the only kit, so choosing a kit is a check that it fits.
2. **Every file from git at the Kit Version.** A Kit Version names a Maintainer Repo commit. A file read from the working tree could hold an edit not yet committed, and the Backend Repo would hold a file no Kit Version has.
3. **Copied by the rows of the Backend Kit's list.** The list, `knowledge/adapted-cases/cbc-backend-design/kit-files.md`, is the one home of which files the Backend Kit holds and where each lands. The Pure Seed wrote its own copy lines, and its paths broke when the Backend Kit's folders moved (ADR-0096). A deliver-the-kit-update Kit Update reads the same list, so a Kit Copy arrives where its old one stands.
4. **Byte for byte.** No Backend Kit file carries a *Decisions* footer, so nothing is stripped, and every Kit Copy can be checked by `cmp`.
5. **On a branch, committed as it arrived.** The delivery's first two commits hold every file byte for byte, nothing changed. So the check compares every file whole, and the history shows forever what arrived, apart from what the birth then wrote.
6. **Two commits, project paths first, the agent's files second.** An agent file never shares a commit with a project file. The Pure Seed's first commit mixed them, and CBC Runs 4, 5 and 6 each landed the delivery again, split by kind (CBC Run 6's reading, FINDING-8, `temp/reading-run-6-2026-11-26.md`).
7. **The check trusts nothing copied.** It reads the Backend Kit at the Kit Version again, and compares each file the delivery landed. A file the delivery missed shows as missing. The Pure Seed's check listed its files by hand, and left some out.
8. **Only four fills, each a commit of its own.** The birth date, the repo's name, the Plan Steps and the list of Kit Copies need no judgment. Every other placeholder is the Backend Repo's to fill, in its Step 0. The repo's name also fills `PLAN.md`'s title, which the Pure Seed left. A fill touches only a file of the Backend Repo's own, or writes `.claude/kit-version.md`, so every Kit Copy stays as it arrived.
9. **Main by fast-forward, every commit kept.** Main moves once, at the birth's end, on the human's word, and its history is never rewritten (Change knowledge, in keeping knowledge, §3, *How a change travels*). Its tip is the start: every Kit Copy as it arrived, with `.claude/kit-version.md`, which a Look for Lessons reads at the *settled snapshot* (§3.2 there, *Read Copy Changes*).
10. **The register row after the check and the fast-forward.** The row's *settled snapshot* is the start, the base of every Look for Lessons. So it is written only once the start is known good, and on main.
11. **The prompt given in the session.** A reviewer's stop written only in a file is skipped by an agent pressed to finish (`knowledge/backbone-ideas/how-an-agent-works.md` §4, *The context window*). So the prompt names the reviewer. It says only what is true of the first session. What Step 0 must reach is the playbook's, filled into `PLAN.md`.

## 4. The ways weighed

Each decided on the reviewer's word, in `PLAN.md`'s Plan Step "The birth of `prepaid-balance`", its decisions:

- **The start straight on main,** the delivery and its fills in the same two commits. Chosen first, then changed at the Agent Skill's first run: no commit showed the delivery as it arrived, and the check had to allow the filled lines (decision 2).
- **Main taking the birth branch squashed,** into one commit or a few, as main took the brief. The commits as arrived would live only on a local branch, and the birth's few commits hold nothing to clean (decision 2).
- **A birth branch holding the start, with Step 0 worked above it,** main moved at Step 0's close. Step 0's branch would hold a commit made before Step 0 opened. The birth branch ends before Step 0 (decision 2).
- **A second Agent Skill that checks,** apart from the one that delivers (`temp/common-ground/between-repos-simulation.md` §5.1, step 2). It guards against a mistake in the delivering steps, but would read the same list, a second text with no source of its own (decision 7).
- **Shell blocks to paste,** as the Pure Seed has. Their hand-written paths broke at ADR-0096, and they are code in a repo of documents only. **A script file** in the Agent Skill's folder is a new kind of file nothing yet needs (decision 8).
- **The prompt as a Backend Kit file,** delivered, so the Backend Repo could change it and offer the change back (`temp/common-ground/between-repos-simulation.md` §5.1, step 3). A file and a row for a text used once per repo (decision 9).
- **Part of the Backend Kit.** The brief names no stack, and each stack Agent Skill refuses to start before its inputs exist (decision 1).

## 5. Why an Agent Skill

Its moment is the human's word, naming an Exploration Repo to birth. Nothing in either repo marks it.

## 6. Not known yet

Each with the trigger that tests it:

- **A birth into a new, empty folder.** It is not written. Its trigger: the first birth with no Exploration Repo before it.
- **A birth that delivers part of the Backend Kit.** Change knowledge's open point (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §4, *A birth*, its *Open*). Its trigger: the first project that wants part of the Backend Kit.
- **A second check, apart from this Agent Skill.** Its trigger: the first birth whose check passes a file later found wrong.
- **The prompt as a Backend Kit file.** Its trigger: the first birth whose prompt needed a change the Backend Repo before it found.
- **Whether the prompt is enough** for the Backend Repo's agent to finish Step 0. Its trigger: `prepaid-balance`'s Step 0.

## 7. The trial

This Adapted Case is on trial from 2026-12-04. Its first use is the Plan Step "The birth of `prepaid-balance`". Its stages are changed when the work shows them wrong, each change a commit of its own, its body saying what the work taught. At that Plan Step's close, a dated note here says what the work did, what it taught, and what is still not known. The close's verdict is one line: kept, changed or dropped.
