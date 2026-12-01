# Explore a project idea, in this repo

<!--
What it is: the Adapted Understanding Text of this repo's own Adapted Case for exploring a project idea, at layer 4 (knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md §3.4, The layer of a repo's work), and Knowledge on Trial. It says why its Instruction Text is as it is.
What it stands on: knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md, the Problem Domain Idea nearest it: the exploring ends where that text's arrow birth starts (§2, The arrows). It adds what comes before the arrow, which that text does not hold, and never retells it.
What stands on it: .claude/skills/explore-project-idea/SKILL.md, its Instruction Text, an Agent Skill.
Its place in the repo: .claude/understanding/ (ADR-0084). It never loads; it is read when its Instruction Text changes.
Why it carries no Foundation Line: this header names what it stands on (knowledge/backbone-ideas/one-home.md §7, What stands on a text).
Its first source, input and not rules: temp/common-ground/between-repos-simulation.md §5.0, An idea's repo, frozen; its "briefing" branch is named exploring here, and its brief made true of any kind of project (§4).
-->

This text says why a project idea is explored in a repo of its own before anything is built, and why the Agent Skill runs as it does. What the birth does after it is Change, in keeping knowledge's (`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §2, *The arrows*).

## 1. Its Defined Terms

- **Exploration Repo:** a repo where one project idea is explored, and decided on, before anything is built. Born, it is a Backend Repo.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Adapted Understanding Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| CBC Framing | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| Failure Case | `temp/common-ground/common-ground-problem.md`, *Defined Terms* |
| Falsifiable Promise | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| Hygiene Base | `knowledge/backbone-ideas/repo-hygiene.md` §1, *Its Defined Terms* |
| Instruction Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Knowledge on Trial | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Repo Register | `knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §1, *Its Defined Terms* |

## 2. A repo of its own

A project idea is explored in its own repo, not in the Maintainer Repo. Two reasons:

- **The exploring stays with the project.** Born, the Exploration Repo keeps its brief and how it was reached. Drafted in the Maintainer Repo's `temp/`, as before, the brief's history stayed there, where the Backend Repo never sees it.
- **A dropped project idea is kept.** Its repo stays on disk, and the register marks it *dropped*. Nothing is deleted, so it can be taken up again.

Any kind of project can be explored: a backend, a frontend, a data tool. Only the birth needs a kit, and the Backend Kit is the only one. A project idea no kit fits waits, its brief finished, until one does.

## 3. The exploring branch

The repo's first commit, the Hygiene Base, sits on main, and main holds nothing more yet. The brief is worked on `exploring`. The exploring is untidy: options tried, dropped, taken up again. Main takes the finished brief once, in one commit, when the human says the brief is finished. So:

- **The untidy work never reaches main.** The Backend Repo starts from a clean brief.
- **The lessons do.** Before the cleanup, each dead end and each rejected option is written, with its why, in the brief's *Rejected options*, which main keeps. The cleanup drops commits, never lessons (Failure Case 9).
- **`exploring` is never rewritten,** and stays local.
- **Nothing on `exploring` cites its commits.** They never reach main, so a citation would point at nothing. The first cleanup found none to fix.
- **Main takes the finished brief in one commit.** The human approves the brief as a whole, so main holds only that. A commit for each part would show versions nobody read as a whole. The steps that led to it stay on `exploring`. No branch is built for it: the commit is staged on main, and the human's word to commit it is the approval.
- **The Hygiene Base comes first.** Every repo carries it from its first commit (`knowledge/backbone-ideas/repo-hygiene.md` §2, *The three files*). It is the same in every repo and no part of the exploring, so it sits on main from the start. `exploring` is cut from it, and main takes the brief on top of it.

## 4. What the brief holds

The brief is what the exploring produces: the text main holds once the exploring is done. It holds:

- the business behind it: who wants it built, what that business does, what it needs, and its goal;
- the project idea: what it would do;
- who it is for, and the problem they have;
- whether it is worth building, and why;
- what building it needs: skills, data, tools, time;
- what can go wrong, as risks;
- what is in and what is out, each with its why, so a later reader can tell what can change;
- what kind of project it is, so the birth can tell which kit fits, or that none does.

The business comes first, because the rest stands on it. Without it, the brief mixes the business that wants the system with the people who use it, and "worth building" has no goal to be weighed against. A project with no business behind it, such as a tool for one person, names whoever wants it built, and why.

Each part is true of any kind of project. The brief came from the text a CBC Run was given before it started (`docs/glossary.md`, *CBC Run Briefing*), and the frozen draft kept its CBC words: "the situation, and what is hostile in it". What is hostile is the world a system defends against (`knowledge/backbone-ideas/cbc-design.md` §4.1, *Environment*), and only a system built by CBC design needs it. So the brief leaves it out. In a Backend Repo, the cbc-framing Agent Skill takes the brief in as the problem as brought, and works out what is hostile from it. A risk the business fears still stays in the brief, in plain words, even one framing later works on, such as a request that repeats, races or times out. What the brief leaves out is framing's precise form: a promise, invariants, facts about the world stated so they can be attacked.

The brief sets no Falsifiable Promise. Setting one is CBC Framing's work, after the birth, inside the Backend Repo.

The brief says what is wanted and why, never how it is built. A technical choice, such as how other systems call it or which database keeps its data, is made after the birth, once framing knows what the system needs. A reader from the business can check "other systems call it over the network". "A REST API" is already a choice. A technical fact the business already has, such as a server it rents, is no choice. It enters as what building it needs, or as an out with its why.

The human decides what the brief holds. The agent drafts on the human's word, and the human's version is what stays: a brief the agent wrote holds the agent's understanding, not the human's (Failure Case 4). So a draft flags what it takes from the Maintainer Repo, and marks a number nobody knows as a guess. The mark shows what to check before a decision rests on it, and whose words it is. A fact, such as who builds it, carries no mark.

Context from the Maintainer Repo comes in only on the human's word, flagged in the draft: its understanding, or what other Backend Repos found. A session run from here can carry it into a brief a Backend Repo is meant to start without. No Failure Case names this yet (`TODO.md`, the item "Sort the simulation of what passes between the repos, and drop it").

Before the human says the brief is finished, it is read once, whole. Parts written one by one can miss what shows only across them: in the first brief, refunds were out, to be made by hand, and nothing could correct a balance.

## 5. The register row

The Maintainer Repo cannot see the Exploration Repo. Without a row, only the human knows it exists (Failure Case 1). So the Agent Skill writes its row when the repo is made: its name, where it lives, and its state. The states are *exploring*, *paused*, *dropped*, *brief done* and *born*. The row changes on the human's word, at each change of state. A row left at *exploring* for a project idea the human let go is older than the human's understanding (Failure Case 2).

The row sits in `ARCHITECTURE.md` §2.5's table. At the birth, the row also becomes the Backend Repo's in the Repo Register. Where the Repo Register lives is decided then (`TODO.md`, the item "Write the birth Agent Skill while the first Backend Repo is born").

## 6. The trial

This Adapted Case is on trial from 2026-11-30. Its first use is the Plan Step "The first Exploration Repo, from project idea to birth" (`PLAN.md`). Its stages are changed when the work shows them wrong, each change a commit of its own, its body saying what the work taught. At that Plan Step's close, a dated note here says what the work did, what it taught, and what is still not known. The close's verdict is one line: kept, changed or dropped.

**2026-12-01, the first use.** The Plan Step carried one brief, `prepaid-balance`'s, to its main, and every gate of the Agent Skill held at the close. 14 agent commits changed this Adapted Case in that one use, 4 of them before the brief's work began.
- **What it taught:** three stages came from the frozen draft, and practice overturned each. The first commit holds the Hygiene Base, not the brief alone, since every repo starts with it (`c8f0b3a1`). Main exists from that commit, not from the cleanup (`8b21e240`). Main takes the brief in one commit, with no clean branch built (`bdeac287`). And the brief starts with the business behind it, since who it is for depends on who wants it built (`22763608`); it says what and why, never how (`057f6b44`).
- **What is still not known:** whether the brief carries what framing needs, §7's last point, until the first birth's framing; whether exploring isolated is ever needed, §7's first point.
- **Verdict:** changed. It stays Knowledge on Trial, for the next exploring.

## 7. Open

- **Where the exploring runs.** The exploring runs from the Maintainer Repo, on the reviewer's word. There the Agent Skill, the commit style and the writing rules are at hand, with nothing written first; context from here comes in only as §4 says. Run in the Exploration Repo itself, isolated, it would need that context delivered there: what it is stays open, and nothing has needed it yet. Its trigger: context from the Maintainer Repo found in a brief unflagged, or the human wanting to explore outside the Maintainer Repo. Its talk: `TODO-CONVERSATION-MEMORY.md` §39, *Where the exploring runs*.
- **"Never pushed" is only told:** a push of every branch takes `exploring` too. Its trigger: the Exploration Repo's first remote.
- **One brief, or the business in a file of its own.** The brief holds the business as its first part, in one file: one human decides both, and one project stands on the business. In the world, a business case and a project's scope are often two documents, with two owners. Its trigger: a second project idea for the same business, or a business part grown past a page. Then the business moves to a file of its own, and each brief points at it.
- **Where exploring ends and framing begins.** Exploring works out what is wanted, and whether it is worth building. Framing states it precisely enough to build from, in whatever way a kit frames. In the Backend Kit, framing is CBC Framing. There, exploring's risks are the project's, while what is hostile belongs to the running system; what the brief says it needs is rough, and CBC Framing defines the system. A brief can drift into framing; where a business's fear ends and framing's precise form begins is §4's. Its trigger: a framing run that finds the brief missing what it needs, or holding framing's work.
