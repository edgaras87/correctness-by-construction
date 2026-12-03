# 0096. Adapted Cases kept in subject folders

Date: 2026-12-03
Status: Accepted (2026-12-03, in the final records commit of the Commit Plan for the subject folders; unchanged since it was proposed); superseded in part by ADR-0098, decisions 2 and 3, the folder `change-knowledge/` and cover-new-work in it.

## Context

ADR-0084 laid out layer 3: in `knowledge/adapted-cases/<Problem Domain>/`, a folder for each group, and in that a folder for each Adapted Case (decision 1; now `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3.5, *Where each layer is kept*).

The Backend Kit's group for keeping knowledge, `keeping-knowledge/`, holds 24 Adapted Cases in one flat folder. They are written from 14 Problem Domain Ideas of CBC backend design, by what each says it stands on:

- records: architecture, backlog, changelog, decisions, devlog, plan, readme, scratch-space;
- agent files: entry-file, decisions-log;
- change: change-a-kit-copy, take-the-kit-update;
- looking back: retrospective, apply-retrospective;
- one idea each: commit-messages, from commit messages; commit-plan, from Commit Sets; cover-new-work, from new knowledge; one-home; own-defined-terms, from Defined Terms; repo-hygiene; shapes-lifecycle, from Output Shapes; visual-comparison; writing, from plain writing;
- two ideas: the Claude Code Tool Binding, from agent files and how an agent works.

The design half is grouped by idea already: each of its groups is written from one Problem Domain Idea (§3.3.2, *Designing a backend by CBC*).

A Backend Repo never sees these folders: each file lands at its own path, which `knowledge/adapted-cases/cbc-backend-design/kit-files.md` names.

## Options considered

- **The flat folder kept.** Rejected: 24 entries, and the path does not say a case's subject.
- **A folder only for an idea with two or more cases,** the other 10 left at the top. Rejected: the top mixes folders and cases, so a name does not say which it is; and a case moves when a second from its idea arrives. It was committed first, and undone by a reset before the push.
- **A folder for every idea.** Rejected: 9 folders holding one case each, and the Tool Binding with no one idea to sit under.

## Decision

1. **In a group written from several Problem Domain Ideas, every Adapted Case sits in a folder of its subject, and none at the group's top.** In `keeping-knowledge/`, six:
   - a folder for each idea two or more cases are written from, named after the idea's file: `records/`, `agent-files/`, `change/`, `looking-back/`;
   - `ways-of-working/`, for the cases written from one idea each: how the work is done everywhere, not what one record or one moment holds;
   - `tool-binding/`, for the Tool Binding, written from two ideas.
2. **A group written from one idea gets no subject folder,** such as `cbc-system-design/`.

## Consequences

- `keeping-knowledge/` holds 6 folders at its top and no case.
- §3.5's rule for layer 3 gains the subject folders.
- Every pointer to the 24 old paths in Living Text moves with them, and `kit-files.md`'s rows with it. Where each file lands in a Backend Repo does not change.
- A new case goes to its idea's folder, or to `ways-of-working/` when it is the first from its idea. When a second case from one idea arrives there, whether the two move to a folder of their own is decided then.
