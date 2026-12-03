# 0097. Our understanding texts in subject folders

Date: 2026-12-03
Status: Accepted (2026-12-03, in the final records commit of the Commit Plan for our subject folders; unchanged since it was proposed); superseded in part by ADR-0098, decisions 2 and 3, the folder `change-knowledge/` and cover-new-work in it.

## Context

This repo's own Adapted Cases are layer 4, kept whole in `.claude/`: the Instruction Text where its kind loads, and the Adapted Understanding Text in `.claude/understanding/`, which never loads (ADR-0084, decision 5; `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3.5, *Where each layer is kept*).

`.claude/understanding/` holds 18 texts in one flat folder. ADR-0096 put the Backend Kit's keeping-knowledge cases in subject folders. By what each of ours says it stands on:

- change: deliver-the-kit-update, explore-project-idea, judge-copy-changes, read-copy-changes;
- records: architecture, conversation-memory;
- one home: foundation-check, one-home;
- one idea each: commit-messages, from commit messages; commit-plan, from Commit Sets; cover-new-work, from new knowledge; defined-terms; entry-file, from agent files; repo-hygiene; visual-comparison; writing, from plain writing;
- two ideas: claude-code-tool-binding, from agent files and how an agent works;
- no idea: refine-old-text, which has nothing above it (ADR-0094).

The Agent Skills and Agent Rules cannot move: Claude Code loads them from `.claude/skills/` and `.claude/rules/`.

## Options considered

- **The flat folder kept.** Rejected: 18 entries, and the path does not say a text's subject.
- **Folders matched to the Backend Kit's.** Rejected: one home would get no folder here though two texts stand on it, and agent files a folder though one text does.

## Decision

1. **ADR-0096's rule holds for this repo's understanding texts, counted on our own cases.** In `.claude/understanding/`, five folders: `change/`, `records/`, `one-home/`, `ways-of-working/` and `tool-binding/`.
2. **A text that stands on no idea goes to `ways-of-working/`,** as refine-old-text does.
3. **The Instruction Texts stay where their kind loads.**

## Consequences

- `.claude/understanding/` holds 5 folders at its top and no text.
- §3.5's rule for layer 4 gains the subject folders.
- Every pointer to the 18 old paths in Living Text moves with them. `.claude/decisions.md`'s entries keep theirs, as history.
- The two sides can differ: one home is a folder here and in the Backend Kit's `ways-of-working/`; agent files is a folder there, and here entry-file is in `ways-of-working/`.
- An Agent Skill or Agent Rule and its understanding text no longer share a path shape; each Instruction Text names its understanding text by path, as before.
