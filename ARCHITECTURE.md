# Architecture

<!-- This repo AS IT IS NOW: what is tied to what, so that changing
     one part shows what else moves. How a part came to be is the
     ADRs' and the devlog's; this page points there and does not
     retell it. The Maintainer Repo's ARCHITECTURE.md
     (.claude/understanding/records/architecture.md;
     ADR-0044, ADR-0068): aiming at about two pages, owning what is
     kept here, what the Backend Kit holds, the table of repos, how
     each rule is held and the codemap, and pointing at the home of
     everything else.

     Written under one rule: state only what is checkable in this
     repo and in its Backend Repos, and mark anything merely intended as
     intended. A line found wrong, or two that contradict, and not
     fixed at once, is a TODO known issue until it is.
     Why the form is as it is: (records, knowledge/backbone-ideas/records.md
     §10, The architecture; and records, in keeping knowledge,
     knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md §5). -->

## Overview

**This repo keeps the understanding of correctness by construction,
and of how its repos are kept, in layers. It keeps the Backend Kit
written from it, and reads back what each Backend Repo learns.**

The ideas, layers 1 and 2 under `knowledge/`, are never shipped
(§1, *What is kept here*). The Backend Kit, layer 3, is what a
Backend Repo works from: it arrives at the Backend Repo's birth, and
newer copies come by a Kit Update (§2, *The Backend Kit and its
repos*). This repo's own Adapted Cases, layer 4, sit in `.claude/`.
Ten rules must hold across all of it (§3, *What must stay true*), and
the codemap says where each thing lives (§4, *Codemap*). What this
repo is for, and how to use it, is `README.md`.

```
          this repo                              a Backend Repo
   ┌────────────────────────┐            ┌──────────────────────────┐
   │ knowledge/             │            │ docs/concept/   copies   │
   │  backbone-ideas/       │            │ .claude/skills/ copies   │
   │  problem-domain-ideas/ │   birth,   │ .claude/rules/  copies   │
   │   the ideas, never     │ then each  │ .claude/shapes/ copies   │
   │   shipped              │ Kit Update │ .claude/understanding/   │
   │  adapted-cases/cbc-    │  ────────▶ │                 copies   │
   │   backend-design/      │            │ .claude/defined-terms.md │
   │   the Backend Kit      │            │ PLAN, TODO, devlog,      │
   │ concept/               │            │ src/ … its own           │
   └────────────────────────┘            └──────────────────────────┘
              ▲                                       │
              └──── we read its changes to its ───────┘
                    copies, and take what holds
```

Where each file lands, and its kind, is `knowledge/adapted-cases/cbc-backend-design/kit-files.md`'s. What a birth
delivers is Change knowledge's (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §4, *A birth*).
How a change travels between this repo and a Backend Repo is Change knowledge,
in keeping knowledge's
(`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §3, *How a change travels*).

---

## 1. What is kept here

The understanding, in the layers
(`knowledge/backbone-ideas/layers-of-knowledge.md` §3, *The layers*).
Each text's header names what it stands on and what stands on it, so
this page lists neither.

### 1.1 The concept

Two texts of the layers: CBC design,
`knowledge/backbone-ideas/cbc-design.md`, for no one kind of system,
and CBC design, in CBC backend design,
`knowledge/problem-domain-ideas/cbc-backend-design/cbc-design-in-cbc-backend-design.md`,
what a backend adds.

- **Canonical here.** The two texts are the concept's canonical text.
  `concept/`, five chapters, `concept/00-cbc.md` first, is the text
  they were written from, kept as it stood then. It ships as Kit
  Copies: a Backend Repo's `docs/concept/` holds a copy. It is not
  what a Backend Repo's reader gets, which is the project's own story
  (ADR-0101). Whether it stays, and for whom, is open
  (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3, *The layers*, the Backend Kit's item 5).
  What a project repo may do to its copy is Change knowledge's
  (`knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §2, *Changing a Kit Copy*). The concept changes only here, in the two texts. `concept/` changes only when a term it uses changes in them.
- **Imported once.** The chapters came from the archive repo,
  `system-design-method`, at its commit `fe0075d`. The copy there is
  a frozen snapshot, never a source.
- **Versioned as a whole**, not per chapter. It is at **v1**.
  CHANGELOG's [Unreleased] holds a change that would make a next
  release v2 (ADR-0048). Whether that release comes is TODO's.
  When its version moves is `CHANGELOG.md`'s header comment.
- **`CHANGELOG.md` goes once the first Kit Update is sent.** A
  Backend Repo pins a Kit Version, and no repo pins the concept
  (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md`
  §6, *No changelog*).
- **It demands nothing by itself.** A chapter cannot be run; the
  method can (§2.1, *The method*).

### 1.2 The ideas

How a repo is kept, and why each rule is as it is: Backbone Ideas in
`knowledge/backbone-ideas/`, and the Problem Domain Ideas of keeping
knowledge and of CBC backend design in
`knowledge/problem-domain-ideas/`. This repo's own Adapted Cases,
written from the ideas of keeping knowledge, sit in `.claude/`
(`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`
§3.5, *Where each layer is kept*). None of it but the concept is about
correctness by construction: the concept is about how a system is
built, the other ideas about how a repo is kept.

## 2. The Backend Kit and its repos

What the Backend Kit holds, by part. Which file ships, where it lands
and its kind is `knowledge/adapted-cases/cbc-backend-design/kit-files.md`'s; this section is a summary of it. How the Backend Kit lands in a
Backend Repo at its birth is Change knowledge's (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §4, *A birth*; `knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §4, *A birth*).

### 2.1 The method

The concept made usable. The method's two
Agent Skills, frame-the-system and build-the-next-slice, and the 4 Output Shapes
their Plan Step Gates read, are kept at
`knowledge/adapted-cases/cbc-backend-design/cbc-system-design/`.
Each is written from CBC design, in CBC backend design, as its
understanding text says. The concept's and the method's words are in
the Backend Kit's terms text.

### 2.2 The stack

The stack's three Agent Skills,
infra-establish, infra-serve and cbc-bootstrap, what one real Spring
and Postgres project taught, are kept beside the method's two. Each
is written from CBC design, in CBC backend design, as its
understanding text says. A Backend Repo not on Spring and PostgreSQL
takes none of them, and how its birth delivers part of the Backend
Kit is open (`knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §4, *A birth*).

### 2.3 Keeping knowledge

The Backend Kit's Record Stubs, its Entry File, its Adapted Cases for
keeping knowledge and its terms text, kept at
`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/` and
`knowledge/adapted-cases/cbc-backend-design/defined-terms/`. A
project with no correctness by construction in it would still want
most of this.

### 2.4 What does not ship

`delivery/installs/pure-seed.md`: how a repo is seeded at its birth,
until the birth Agent Skill replaces it (`TODO.md`, the item "Write
the birth Agent Skill while the first Backend Repo is born"). A
Backend Repo never sees it. Nor does it see
`docs/baselines/spring-slice-reference.md`, held material opened once
at a Release (ADR-0033).

### 2.5 The repos

Each repo born from this one. A CBC Run, born before 2026-11-29,
built a real system from this repo's older texts; a repo born since
is a Backend Repo. We call a CBC Run by its ordinal. It names itself
at one of its Plan Steps, and until then has only ours:

| ours | its own | where | state |
|---|---|---|---|
| CBC Run 1 | — | `~/IdeaProjects/cbc-pure-run` | frozen |
| CBC Run 2 | — | `~/IdeaProjects/cbc-pure-run-2` | idle since its Step 0 |
| CBC Run 3 | `never-oversold` | `~/IdeaProjects/cbc-pure-run-3` | idle since 2026-10-18 |
| CBC Run 4 | `safe-reservation-2` | `~/IdeaProjects/cbc-pure-run-4` | through Release, judged (ADR-0089) |
| CBC Run 5 | `event-tickets` | `~/IdeaProjects/cbc-pure-run-5` | through Release, judged (ADR-0089) |
| CBC Run 6 | `checkout` | `~/IdeaProjects/cbc-pure-run-6` | through Release, judged (ADR-0089) |
| — | `prepaid-balance` | `~/IdeaProjects/prepaid-balance` | brief done |

The last row is not a CBC Run. It is an Exploration Repo: a repo where one project idea is explored before anything is built (`.claude/understanding/change-knowledge/explore-project-idea.md` §1, *Its Defined Terms*).

No CBC Run is read or delivered by the old exchange again (ADR-0091). A
CBC Run whose work resumes becomes a Backend Repo first; how is open,
its trigger the first CBC Run whose work resumes.

## 3. What must stay true

Each rule that must hold across this repo, where it is stated, and
what holds it. This repo has no runtime, so a rule is held by a line
kept in a file, a header comment, a procedure, the
layout of the tree, or a check at commit review.

| Rule | Stated in | Held by |
|---|---|---|
| The concept is canonical here; the archive repo it came from, `system-design-method`, is a frozen snapshot, never a source | §1.1, *The concept* | commit review |
| A concept change that could invalidate what derives from it lands with a version entry | `CHANGELOG.md`'s header comment (ADR-0003) | commit review |
| Every Agent Skill of the method names the idea it is written from | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3.3.2, *Designing a backend by CBC* | its understanding text's header, "What it stands on", and commit review |
| Every file a Backend Repo receives has its original here, in the Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms*, the Backend Kit | the deliver-the-kit-update Agent Skill, which makes a Kit Update only from the Backend Kit's files |
| An idea never ships: a Backend Repo receives only what is adapted from it | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3, *The layers* | the tree: ideas sit under `knowledge/backbone-ideas/` and `knowledge/problem-domain-ideas/`, and a Kit Update takes only the Backend Kit's files |
| No text explains a rule that no longer holds | `knowledge/backbone-ideas/one-home.md` §7, *What stands on a text* and §8, *A disagreement* (ADR-0025) | the Foundation Check, `.claude/rules/foundation-check.md`, at each commit |
| Agent side and project side never share a commit | (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*) | the commit-messages Agent Skill, and commit review |
| The *settled snapshot* never moves past what was read, judged and acted on | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §3.2, *Read Copy Changes* | the judge-copy-changes Agent Skill, whose Stage 6 moves it last |
| A Record Stub goes once, at birth, and is the Backend Repo's own after it | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3, *The layers*, the Backend Kit's item 4 | commit review |
| A Backend Repo works from copies, changes one only when it fails, and sends no file up | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §3, *How a change travels*; `knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §2, *Changing a Kit Copy* | the read-copy-changes, judge-copy-changes and deliver-the-kit-update Agent Skills; the Backend Kit's change-a-kit-copy and take-the-kit-update |

## 4. Codemap

<!-- Where to find things. Descriptions start at column 22; a path
     too long for that column moves every line, so a new one is
     fitted to it (ADR-0044). -->

A line marked *record* is one of the records; what each answers is records'
(`knowledge/backbone-ideas/records.md` §3, *The records*).

```
README.md            record
ARCHITECTURE.md      record: this page
PLAN.md              record
TODO.md              record
TODO-CONVERSATION-MEMORY.md
                     record
CHANGELOG.md         record, until the first Kit Update is sent (§1.1)
devlog/              record
concept/             the concept's first text: five chapters, 00-cbc.md first, shipped as Kit Copies (§1.1)
knowledge/           the layers model, one folder per layer (ADR-0084)
├── backbone-ideas/  layer 1: the Backbone Ideas
├── problem-domain-ideas/
│                    layer 2: the Problem Domain Ideas, by Problem Domain
└── adapted-cases/   layer 3: the Backend Kit's Adapted Cases, by Problem Domain and group
docs/
├── adr/             record
└── baselines/       held baselines, never shipped (ADR-0035; §2.4)
delivery/
└── installs/        how a repo is seeded at its birth (§2.4)
temp/                drafts and kept files, tracked, deleted once the work that needed them is done
CLAUDE.md, .claude/  this repo's work arrangement; .claude/decisions.md
                     is a record; .claude/understanding/ holds why an
                     Agent Rule or Agent Skill built on it is as it is,
                     and never loads (ADR-0084)
.editorconfig        hygiene: editor settings
.gitattributes       hygiene: line endings and diffs
.gitignore           hygiene: what git leaves untracked
COMMIT-PLAN.md       record, when present
```

---

## The words

Each Defined Term the architecture uses is defined at its home under `knowledge/` or `.claude/understanding/`, found by a search for its bold mark (`.claude/rules/writing.md`, rule 9).
