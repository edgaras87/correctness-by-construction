# correctness-by-construction

A Concept Repo (`docs/models/tiers.md` §2.2, *Concept Repos*, in git at `3ff99c86`): one
concept in plain words, and what is made from it. It is the
Concept Deliverer. A project repo builds a real system by the
concept: a CBC Run, born before 2026-11-29, or a Backend Repo, born
from the Backend Kit and read back from here. Documents only — no code, no CBC Runs
(`README.md`).

## Records

<!-- When to open which record. The record teaches the rest, but only
     once opened, and nothing else says when. Three things per row:
     the moment, what it holds, the path. Never the rule itself: what
     an ADR contains is inside the ADR. What it holds summarizes the
     record's row in records' list of the records
     (knowledge/backbone-ideas/records.md §3, The records). Adding a record means
     adding its row (knowledge/backbone-ideas/records.md §12, The Records Table). -->

| When | What's in it | Record |
|---|---|---|
| Opening a Plan Step, or closing its Plan Step Gate | The Plan Step Form, and the open Plan Step | PLAN.md |
| A decision taken, options rejected | Decisions and why | docs/adr/ |
| Starting work, or noticing something to do later | What's next; the backlog | TODO.md |
| A talk shaped a TODO item or an open question, or one is being worked | The Conversation Memory of each item, on trial | TODO-CONVERSATION-MEMORY.md |
| Session ending, a dead end hit, or a TODO item added | Work history, dead ends, a TODO item's story | devlog/<YYYY-MM>.md |
| The concept changed, or an Agent Skill derived from or checked against it | What changed, for those who pin a concept version | CHANGELOG.md |
| Something became true the outside should see | The first page: what this is, how to use it | README.md |
| How the repo's parts tie together changed | What stands now, and how its parts tie | ARCHITECTURE.md |
| Meeting a Glossary Name, or defining a thing where writing rule 9 applies | The Glossary Names, each pointing at its home | docs/glossary.md |
| Agent setup changed | Decision, why, rejected options | .claude/decisions.md |
| Work needs more than one commit | In-flight Commit Set | COMMIT-PLAN.md (when present) |

<!-- This file is loaded in full on every task, relevant or not
     (knowledge/backbone-ideas/agent-files.md §6, The Entry File's size), so every line
     below passes three tests or leaves
     (knowledge/backbone-ideas/agent-files.md §5, How the Entry File is written):
     1. True of this project and nowhere else. Otherwise it belongs to
        an idea, at its home, stated once.
     2. No moment. Otherwise it goes where the moment is: the record's
        Record Stub, README, a project Agent Skill, or a Paths Rule in
        .claude/rules/ for one directory.
     3. Nothing else would deliver it: a stance, or a fact nobody
        would notice was missing.
     Longer than a screen means a line is failing. Shrinking it is
     maintenance, not tidying.
     This repo's own Adapted Case for its Entry File. Why it is as it
     is: .claude/understanding/entry-file.md. -->

## Local rules

- Before writing a new text for the layers of knowledge, read where it goes: `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3.5, *Where each layer is kept*.
