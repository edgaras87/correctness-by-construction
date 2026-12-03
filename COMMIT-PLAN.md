# Commit Plan: our understanding texts in subject folders

## Summary — the state after all commits

`.claude/understanding/` holds 5 folders and no text at its top. Each
of this repo's own 18 Adapted Understanding Texts sits in the folder
of its subject, by ADR-0096's rule, counted on our own cases:

- `change/`: deliver-the-kit-update, explore-project-idea,
  judge-copy-changes, read-copy-changes;
- `records/`: architecture, conversation-memory;
- `one-home/`: foundation-check, one-home;
- `ways-of-working/`: commit-messages, commit-plan, cover-new-work,
  defined-terms, entry-file, refine-old-text, repo-hygiene,
  visual-comparison, writing;
- `tool-binding/`: claude-code-tool-binding.

The Agent Skills and Agent Rules stay where Claude Code loads them.
The layers of knowledge, in keeping knowledge, §3.5, *Where each layer
is kept*, says layer 4's understanding texts are kept by subject.

## Commits

**1. `docs: add commit plan for our subject folders`**
This file, once agreed.

**2. `docs(adr): ADR-0097, our texts in subject folders`**
The decision, Proposed: ADR-0096's rule applied to layer 4's
understanding texts, counted on our own cases; refine-old-text, which
stands on no idea (ADR-0094), in `ways-of-working/`. Rejected: the
flat folder; folders matched to the Backend Kit's, which would give
one-home no folder here though two texts stand on it, and agent files
a folder though only one text stands on it.

**3. `docs(agent): our understanding texts move by subject`**
The 18 texts moved by `git mv`, and in the same commit the 27
agent-side pointers to them in 17 files, `CLAUDE.md` among them.
`.claude/decisions.md`'s 4 are in its entries, history, and stay.

**4. `docs: the layers text and records follow our folders`**
§3.5's layer-4 rule gains the subject folders, and the 22
project-side pointers follow, in 6 files: `TODO.md` 9, the simulation
draft 5, Change, in keeping knowledge, 3, `ARCHITECTURE.md` 2,
`TODO-CONVERSATION-MEMORY.md`'s header 2, Defined Terms, in keeping
knowledge, 1. The Foundation Check runs on §3.5 and on the two
keeping-knowledge texts. The next commit after 3, since no commit
straddles agent and project paths.

**5. `docs: ADR-0097 accepted`**
The final records commit, after the sweep for every old path finds
none in Living Text.

**6. `docs: close commit plan for our subject folders`**
Deletes this file; its body says what diverged.

## Decisions taken inside this Commit Plan

- **`kit-files.md` is not touched.** Its 8 hits that share our names
  are landing paths in a Backend Repo, such as
  `.claude/understanding/one-home.md` for the Backend Kit's one-home
  case.
- **The move goes first, the rule after.** The files are agent paths
  and §3.5 is not, so they cannot share a commit. Between commits 3
  and 4, project texts point at the old paths for one commit.
- **The two sides need not match.** Each follows ADR-0096's rule
  counted on its own cases, so one-home is a folder here and agent
  files is not.
- **The defined-terms Agent Rule's `paths:` already reaches
  `.claude/understanding/**`,** so it loads for the moved texts.
- **On main, no branch and no Plan Step.**
