# Commit Plan: Change becomes Change knowledge

## Summary — the state after all commits

The Backbone Idea Change, and its two Problem Domain Ideas, are named
Change knowledge, beside their sibling New knowledge:

- `knowledge/backbone-ideas/change-knowledge.md`, *Change knowledge*;
- `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md`, *Change knowledge, in keeping knowledge*;
- `knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md`, *Change knowledge, in CBC backend design*.

Their subject folders follow the name, and cover-new-work joins them,
in both places:

- the Backend Kit's `keeping-knowledge/change-knowledge/`:
  change-a-kit-copy, cover-new-work, take-the-kit-update;
- our `.claude/understanding/change-knowledge/`: cover-new-work,
  deliver-the-kit-update, explore-project-idea, judge-copy-changes,
  read-copy-changes.

The layers of knowledge, in keeping knowledge, §3.5, *Where each layer
is kept*, says why cover-new-work sits there: it writes knowledge no
text holds yet, which Change knowledge's §2 counts as a change. Every
pointer and every use of the name in Living Text follows. A Backend
Repo's landing paths do not change.

§3.5 also holds a new rule: an idea's name is plain words, never a
Defined Term. The Defined Terms an idea is about are defined in its
§1, and borrowed where they are used. Three ideas break it, Commit
sets, Defined Terms and Output Shapes; a TODO item renames them in a
second Commit Set, before the birth resumes. The birth resumes with the new
name in every text it is written from.

## Commits

**1. `docs: add commit plan for Change knowledge`**
This file, once agreed.

**2. `docs(adr): ADR-0098, Change becomes Change knowledge`**
The decisions, Proposed, each the reviewer's of 2026-12-03:
- the name, in sentence case like New knowledge. Rejected: Change
  Idea, which every idea is, and which reads as a Problem Domain
  Idea's Defined Term;
- the subject folders named after it, as ADR-0096's rule says;
- cover-new-work in `change-knowledge/`, on both sides. Rejected:
  `ways-of-working/`, where ADR-0096 and ADR-0097 put it; one folder
  named for both ideas, such as `knowledge/` or `touch-knowledge/`.

It amends ADR-0088 in its name, and ADR-0096 and ADR-0097 in where
cover-new-work sits.

**3. `docs: Change becomes Change knowledge`**
The three idea files renamed by `git mv`, and their titles. In the
same commit, every project-side pointer to the three paths, about 137
lines in 36 files, and every project-side use of the name, about 75
lines in 23 files, each line read before it changes. The Foundation
Check runs on the three ideas: their content does not change, so the
ending is "they agree", one line for each.

**3b. `docs(adr): ADR-0098 takes the idea-name rule`**
Decision 4, the reviewer's of 2026-12-03: an idea's name is plain
words, never a Defined Term; the Defined Terms it is about are defined
in its §1 and borrowed. Rejected: idea titles keeping a Defined Term's
capitals, which forces a rename when a term inside takes the idea's
words; each idea's name a Defined Term, which retells the idea's own
opening; idea titles all lowercase, their Defined Terms kept, which
splits idea titles from section titles; Defined Term and Output Shape
dropped as Defined Terms, which frees their meaning to drift. Inserted
when the rule was decided, after commit 3.

**3c. `docs: TODO renames the ideas named as Defined Terms`**
The item for the second Commit Set: Commit sets, Defined Terms and
Output Shapes, eight idea files, each name chosen with the reviewer.
Its trigger, this Commit Set's close. Inserted with 3b.

**4. `docs: the Backend Kit's change cases move to change-knowledge/`**
`keeping-knowledge/change/` renamed `change-knowledge/`, and
cover-new-work's Adapted Case moved into it from `ways-of-working/`.
`kit-files.md`'s source column follows; its landing column does not.
§3.5 names the folder and says why cover-new-work sits there, and
its *Rules* gain the idea-name rule beside "A file is named after its
idea". The Foundation Check runs on §3.5. The other project-side pointers to
the Backend Kit's paths follow.

**5. `docs(agent): agent files follow Change knowledge`**
`.claude/understanding/change/` renamed `change-knowledge/`, and our
`cover-new-work.md` moved into it from `ways-of-working/`. In the same
commit, every agent-side pointer: about 53 lines in 11 files to the
three ideas, 1 to the Backend Kit's folder, 6 in 5 files to our own
texts; and every agent-side use of the name, about 16 lines in 11
files. `.claude/decisions.md`'s entries are history, and stay.

**6. `docs: the records follow our change-knowledge folder`**
The project-side pointers to our moved texts, about 6 lines in 4
files, §3.5's example path among them. The next commit after 5, since
no commit straddles agent and project paths.

**7. `docs: ADR-0098 accepted`**
The final records commit, after the sweep for every old path, name
and title finds none in Living Text, the text grepped unwrapped.

**8. `docs: close commit plan for Change knowledge`**
Deletes this file; its body says what diverged.

## Decisions taken inside this Commit Plan

- **Every count above is from a grep before the work, of lines, not
  of hits.** Each hit is read before it changes: the plain verb
  "change" and the Defined Terms built on the word, such as Copy
  Change, Change Record and Change Walk, stay.
- **History stays:** the devlog, closed ADRs, `.claude/decisions.md`'s
  entries, the parts of `TODO-CONVERSATION-MEMORY.md`, and `temp/`,
  where no draft is in force.
- **No CHANGELOG entry.** The concept does not change, and no Agent
  Skill derived from it changes in meaning.
- **For one commit, a pointer runs ahead or behind.** Between commits
  3 and 5, agent texts point at the old idea paths; between 5 and 6,
  project texts point at our old folder. No commit points at a path
  that does not exist yet.
- **On its own branch, `change-knowledge-2026-12-03`, cut from main;
  no Plan Step.** Main takes it by fast-forward on the reviewer's word.
  Then `birth-2026-12-03` is fast-forwarded to main, and the birth
  resumes.
