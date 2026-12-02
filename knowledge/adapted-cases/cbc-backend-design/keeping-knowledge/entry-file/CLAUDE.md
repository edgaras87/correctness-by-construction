# <working-name>

A backend service to be built by correctness-by-construction. Its
design is derived from one Falsifiable Promise: what must never
happen first, features last. The problem arrives with the CBC Run
Briefing.

<!-- This paragraph states only what never changes: the method,
     the problem once the CBC Run Briefing names it, its CBC Framing
     date. No current state. A state clause is true at one time, and
     stales at every Plan Step's close. Where the project stands is
     PLAN's, by the records table. -->

## Correctness by construction

The method is in `docs/concept/`. Read `docs/concept/00-cbc.md` first.
The other chapters deepen it. It is not restated here: the order of
questions lives there, and the method's reading of each record
lives in that record's own comments.

Until the CBC Framing Exports exist (the frame-the-system Agent Skill
creates them, under `docs/system/`), the project is before CBC
Framing. The only method work then is running the frame-the-system Agent
Skill jointly with the reviewer. Never invent the CBC Framing
Exports to fill the gap.

`docs/concept/`, and the Agent Skills, Agent Rules, Output Shapes and Approaches on Trial
that arrived from the Backend Kit, are Kit Copies; how one is changed
is `.claude/rules/change-a-kit-copy.md`. An Agent Skill, Agent Rule or Approach on Trial
this Backend Repo writes is its own. The Defined Terms the Kit Copies use
are in `.claude/defined-terms.md`; this Backend Repo's own are
`docs/defined-terms.md`'s.

## Records

<!-- When to open which record. The record teaches the rest, but only
     once opened, and nothing else says when. Three things per row:
     the moment, what it holds, the path. Never the rule itself: what
     an ADR contains is inside the ADR. Adding a record means adding
     its row. -->

| When | What's in it | Record |
|---|---|---|
| Starting work, or closing a Plan Step Gate | Current state, next Plan Steps, Plan Step Gates | PLAN.md |
| A decision taken, options rejected | Decisions and why | docs/adr/ |
| Noticed something, not doing it now | Backlog | TODO.md |
| Session ending, a dead end hit, or a TODO item added | Work history, dead ends, a TODO item's story | devlog/devlog.md |
| Shipped something users can see | What changed, for users | CHANGELOG.md |
| The system's structure changed, or asking what an Invariant Slice may rely on | The system as it stands: its components, what an Invariant Slice may rely on, one row per invariant | ARCHITECTURE.md |
| The Falsifiable Promise, the System Layers or the Invariant Slices are in question | CBC Framing Intent, System Definition, Invariant Slice Registry | docs/system/ |
| Meeting a Defined Term or a tag you do not know, or defining a thing | The Defined Terms and tag kinds this Backend Repo coins, one entry each; the Backend Kit's are in `.claude/defined-terms.md` | docs/defined-terms.md |
| Something became true the outside should see | The first page: what this is, how to use it | README.md |
| Agent setup changed | Decision, why, rejected options | .claude/decisions.md |
| The CBC Run has finished building, before Release | What the next CBC Run does differently, and where each lesson lands | RETRO.md (when present) |
| Work needs more than one commit | In-flight Commit Set | COMMIT-PLAN.md (when present) |

<!-- This file is loaded in full on every task, relevant or not, so
     every line below passes three tests or leaves
     (agent files, kept in the Maintainer Repo, How the Entry File is written):
     1. True of this project and nowhere else. Otherwise it belongs in a
        delivered Agent Skill, Agent Rule or Record Stub, stated once.
     2. No moment. Otherwise it goes where the moment is: the record's
        Record Stub, README, a project Agent Skill, or .claude/rules/ with a
        paths: list for an Agent Rule about one directory.
     3. Nothing else would deliver it: a stance, or a fact nobody
        would notice was missing.
     Longer than a screen means a line is failing. Shrinking it is
     maintenance, not tidying.
     Born from the Backend Kit's Entry File: this repo's own from
     birth, never a Kit Copy. Why it is as it is: agent files, in CBC
     backend design, kept in the Maintainer Repo. -->

## Local rules

- Nothing before the CBC Run Briefing names the problem.
