# Commit Plan: the Backend Kit's keeping-knowledge cases in subject folders

## Summary — the state after all commits

`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/` holds
6 folders and no Adapted Case at its top. Each case sits in the folder
of its subject:

- `records/`: architecture, backlog, changelog, decisions, devlog,
  plan, readme, scratch-space;
- `agent-files/`: entry-file, decisions-log;
- `change/`: change-a-kit-copy, take-the-kit-update;
- `looking-back/`: retrospective, apply-retrospective;
- `ways-of-working/`: commit-messages, commit-plan, cover-new-work,
  one-home, own-defined-terms, repo-hygiene, shapes-lifecycle,
  visual-comparison, writing;
- `tool-binding/`: claude-code-tool-binding.

The layers of knowledge, in keeping knowledge, §3.5, *Where each layer
is kept*, says which case goes in which folder. A Backend Repo sees
no change: every file lands where it landed before.

## Commits

**1. `docs: add commit plan for the subject folders`**
This file, once agreed.

**2. `docs(adr): ADR-0096, cases kept in subject folders`**
The decision, Proposed. Rejected: the flat folder; a folder only for
an idea with two or more cases, which leaves a mixed top and moves a
case when a second from its idea arrives; a folder for every idea,
9 of them holding one case. It amends ADR-0084's layout.

**3. `docs: keeping-knowledge's cases move to subject folders`**
The 24 folders moved by `git mv`, and in the same commit:
- §3.5's rule for layer 3 gains the subject folders;
- every project-side pointer to the old paths, 65 found by script in
  10 files: `kit-files.md` 42, `pure-seed.md` 6, Change, in CBC
  backend design, 6, `TODO.md` 3, looking back, in CBC backend design,
  2, the simulation draft 2, `PLAN.md` 1, the baseline's header 1,
  repo hygiene 1, Defined Terms, in CBC backend design, 1.

The Foundation Check runs on §3.5, on `kit-files.md` and on each
moved text's header that names what stands on it. One commit, since
the rule and the tree are true only together.

**4. `docs(agent): nine agent texts follow the subject folders`**
The 11 pointers in 9 agent files, among them the foundation-check
Agent Rule, the explore-project-idea Agent Skill, auto-run and six
understanding texts. Its own commit, since no commit straddles agent
and project paths.

**5. `docs: ADR-0096 accepted`**
The final records commit, after the sweep for every old path finds
none in Living Text.

**6. `docs: close commit plan for the subject folders`**
Deletes this file; its body says what diverged.

## Decisions taken inside this Commit Plan

- **ADR-0096 keeps its number.** The first ADR-0096 was undone by a
  reset before it was pushed, so the number is free.
- **The rule and the move are one commit.** §3.5 alone would state a
  layout the tree does not have; the move alone would break §3.5.
- **A folder is named after its subject:** an idea's file name for
  the four ideas, `ways-of-working` for the cases written from one
  idea each, `tool-binding` for the Tool Binding, which stands on two.
- **A new case goes to its idea's folder, or to `ways-of-working/`**
  when it is the first from its idea. When a second case from one
  idea arrives there, the two may move to a folder of their own: a
  choice made then, and in the ADR's consequences, not a rule now.
- **`cbc-system-design/` gets no subject folders.** It is already one
  idea's group, CBC design.
- **The baseline's header and the simulation draft are fixed** with
  the rest: a header comment is Living Text, and the draft's pointers
  were kept true before (`74699e4f`).
- **On main, no branch and no Plan Step.**
- **No Kit Update is due.** No Backend Repo exists yet, and
  `kit-files.md` maps each file to the same landing path as before.
