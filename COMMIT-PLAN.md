# Commit Plan: the Backend Kit takes its decided words

## Summary — the state after all commits

Every Backend Kit text under `knowledge/adapted-cases/cbc-backend-design/`,
and the concept chapters the Backend Kit ships, use the words TODO's
rename item and this Plan Step decided. "CBC Run", "this repo" and
"this project" read "this Backend Repo" wherever they mean the
reader's own repo, and "CBC Run" stays only where it names a real CBC
Run, born before 2026-11-29. The Project Brief stands in place of the
CBC Run Briefing, and framing points at `BRIEF.md` with no copy. Concept
Deliverer, CBC Run Reading, CBC Run Hand-off, Pure Seed, Concept Repo,
Work Approach and Approach on Trial stand nowhere in the Backend Kit.
The terms text has an entry for every Defined Term the Backend Kit uses.
TODO's rename item is gone, and the records that named the old words
follow.

This is stages 4 to 6 of the Plan Step "The Backend Kit's words, before
the birth". Stage 7, the close, is the Plan Step's, after this Commit
Plan closes.

## Commits

**1. `docs: the Project Brief replaces the CBC Run Briefing`**
Decisions 1 to 3, one change across the files that hold it: the terms
text's entry, the frame-the-system Agent Skill's paragraph with no copy,
the devlog stub's line, the playbook's comment and its line on
questions for one repo, the Entry File and the README stub. A commit of
its own: it changes a rule, framing's first act, not only words.

**2. `docs: the method's Agent Skills take the decided words`**
frame-the-system and build-the-next-slice, with their references and
understanding texts: about 24 lines of "CBC Run", and the few of "this
repo", "this project" and CBC Run Reading. Each line read: a real CBC
Run keeps its name.

**3. `docs: the stack's Agent Skills take the decided words`**
cbc-bootstrap, infra-establish and infra-serve: about 58 lines of "CBC
Run". Apart from commit 2, since the stack is a set of its own a
Backend Repo may leave out.

**4. `docs: the record stubs take the decided words`**
The Record Stubs and the playbook under `keeping-knowledge/`: PLAN,
the playbook, CHANGELOG, devlog, README, TODO, ARCHITECTURE, the
decisions, the scratch space. Decisions 4 to 6 land here: the
Maintainer Repo makes the swap at birth, the Concept Repo example goes,
and the playbook's opening item reads in plain words. "The next CBC
Run" reads "the next Backend Repo".

**5. `docs: the kit's own Agent Skills and Rules take the words`**
The rest of `keeping-knowledge/`: cover-new-work, take-the-kit-update,
change-a-kit-copy, writing, one-home, commit-messages, the Entry File,
and the understanding texts. The 6 lines that name Approach on Trial
change here.

**6. `docs: the concept's headers name the Maintainer Repo`**
The 5 concept chapters' header comments say "kept in the Concept
Deliverer". A commit of its own: `concept/` is a Canonical Description,
so the Foundation Check runs on it.

**7. `docs: the terms text takes the decided words`** *(provisional)*
Stage 5. "This repo" reads "this Backend Repo" on its 23 lines; the
CBC Run entry is narrowed to the repos born before 2026-11-29, its home
this text; Backend Repo gets its entry; every Defined Term the Backend
Kit uses and lacks gets one; the establishment walk's *The Names
defined here* stops repeating entries in bold. Its split waits on the
script's exact list of missing entries; it may become two commits.

**8. `docs: the records follow the Backend Kit's words`** *(provisional)*
Stage 6: `CHANGELOG.md`'s [Unreleased] entries name the new Agent
Skills; TODO's rename item leaves TODO, and its decided words are
recorded where they still need to be read; the map's rows; the PLAN
Now line. Its wording waits on what commits 1 to 7 leave.

## Decisions taken inside this Commit Plan

- **The concept chapters are in.** They are Kit Copies
  (`knowledge/adapted-cases/cbc-backend-design/kit-files.md`), so the
  decision on Concept Deliverer, taken for the whole Backend Kit,
  reaches them. The Plan Step's goal named only
  `knowledge/adapted-cases/cbc-backend-design/`.
- **Split by file group, one commit each,** so each can be read in one
  sitting. Reverting one leaves the Backend Kit with old words in that
  group alone, as before this Plan Step, which is coherent.
- **The Project Brief first,** since it changes a rule and later
  commits would otherwise touch its lines twice.
- **No small commits.** Every commit is a boundary.
