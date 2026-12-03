# Commit Plan: a Backend Repo's understanding texts in subject folders

## Summary — the state after all commits

The 18 Adapted Understanding Texts the Backend Kit delivers land in a
Backend Repo's `.claude/understanding/` in subject folders, one level,
none at the top (`PLAN.md`, the birth Plan Step, decision 5):

- `cbc-system-design/`: frame-the-system, build-the-next-slice,
  cbc-bootstrap, infra-establish, infra-serve;
- `change-knowledge/`: change-a-kit-copy, take-the-kit-update,
  cover-new-work;
- `looking-back/`: retrospective, apply-retrospective;
- `ways-of-working/`: commit-messages, commit-plan, one-home,
  repo-hygiene, shapes-lifecycle, visual-comparison, writing;
- `tool-binding/`: claude-code-tool-binding.

Each folder is the text's subject folder in the Backend Kit; a group
with no subject folders, the CBC design group, gives its own name. A
Backend Repo's own new understanding text goes in a folder the same
way. §3.5 of the layers of knowledge, in keeping knowledge, holds the
rule; `kit-files.md` holds each landing path; the change-a-kit-copy
and cover-new-work Adapted Cases tell a Backend Repo. Our own
cover-new-work Agent Skill names our subject folders too. This is the
birth Plan Step's stage 1b.

## Commits

**1. `docs: add commit plan for grouped understanding`**
This file, once agreed.

**2. `docs(adr): ADR-0100, a Backend Repo's understanding by subject`**
Proposed. Decision 5 of the birth Plan Step: the folders above, one
level; a Backend Repo's own text in a folder the same way. Rejected:
the Backend Kit's whole tree mirrored, its `keeping-knowledge/` level
holding one entry; the flat folder, unlike ours (ADR-0097).

**3. `docs: §3.5 groups a Backend Repo's understanding texts`**
§3.5's line "A Backend Repo's layer 4 is kept in the Backend Repo"
gains where its Adapted Understanding Texts sit, and how a folder is
named. The Foundation Check runs on §3.5.

**4. `docs: the Backend Kit's understanding texts land by subject`**
`kit-files.md`'s 18 landing paths, and in the same commit the 8
pointers in Backend Kit texts to a landing path: 1 in cbc-bootstrap's
understanding text, 2 in infra-establish's header, 1 in infra-serve's,
and 1 in each of the 4 Output Shapes' header. Pointers and paths move
together, so no commit points at a path that does not exist.

**5. `docs: two Backend Kit cases name the subject folder`**
change-a-kit-copy's rule 3, which finds a Kit Copy's understanding
text at `.claude/understanding/<name>.md`, and the Backend Kit's
cover-new-work Agent Skill, which writes a new one there, name the
subject folder. Their understanding texts are read, and change only
where they say the flat path.

**6. `docs(agent): cover-new-work names our subject folder`**
Our cover-new-work Agent Skill still says `.claude/understanding/<name>.md`,
a line ADR-0097 missed. It names the folder of the text's subject, by
§3.5. An agent file, so a commit of its own.

**7. `docs: ADR-0100 accepted`**
The final records commit, after a sweep for every flat
`.claude/understanding/<name>.md` in Living Text.

**8. `docs: close commit plan for grouped understanding`**
Deletes this file; its body says what diverged.

## Decisions taken inside this Commit Plan

- **On the birth Plan Step's branch, `birth-2026-12-03`.** It is that
  Plan Step's stage 1b, so its commits are the Plan Step's.
- **`pure-seed.md` is not changed.** It copies to flat paths, and it
  is retired by the birth; the birth Agent Skill reads each landing
  path from `kit-files.md`.
- **A Backend Repo's folder name follows the Backend Kit's tree,** not
  a count of its own cases as ours does: it receives the Kit's cases
  whole, and finds each by the Kit's subject.
- **Commit 6 is a fix beside the work,** found while counting: our
  Agent Skill's line has been stale since ADR-0097.
