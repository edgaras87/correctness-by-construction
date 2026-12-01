# Architecture

<!-- This repo AS IT IS NOW: what is tied to what, so that changing
     one part shows what else moves. How a part came to be is the
     ADRs' and the devlog's; this page points there and does not
     retell it. The Concept Deliverer's ARCHITECTURE.md
     (.claude/understanding/architecture.md;
     ADR-0044, ADR-0068): aiming at about two pages, owning the pairing of
     stated and made usable, the table of CBC Runs, how each rule is held and the codemap, and
     pointing at the home of everything else.

     Written under one rule: state only what is checkable in this
     repo and in the CBC Runs, and mark anything merely intended as
     intended. A line found wrong, or two that contradict, and not
     fixed at once, is a TODO known issue until it is.
     Why the form is as it is: (records, knowledge/backbone-ideas/records.md
     §10, The architecture; and records, in keeping knowledge,
     knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md §5). -->

## Overview

**This repo states a concept and its conventions, ships each made
usable to CBC Runs, and reads back what the CBC Runs learn.**

Two bodies of writing are stated here and never ship: the concept,
now CBC design and its backend case in `knowledge/` (§1.1, *The
concept*), and the conventions, now the ideas of the layers in
`knowledge/` (§1.2, *The conventions*), beside the Idea Models in
`docs/models/`. Each is made usable as something that
does ship: the concept as the method, the conventions as the
Container Group (§1, *What is stated here*). A CBC Run is born from
that delivery. It takes newer copies at each Delivery Pin, and is
read back here. What it learned changes our Master Copies (§2, *The
delivery and the CBC Runs*). Eleven rules must hold across all of it (§3, *What must stay true*), and the
codemap says where each thing lives (§4, *Codemap*). What this repo is for, and
how to use it, is `README.md`.

```
          this repo                              a CBC Run
   ┌────────────────────────┐            ┌────────────────────────┐
   │ concept/               │            │ docs/concept/   copy   │
   │ delivery/method/       │  staged ─▶ │ .claude/skills/ copies │
   │ delivery/spring-…/     │  into its  │ .claude/rules/  copies │
   │ delivery/container/    │   temp/    │ .claude/shapes/ copies │
   │                        │            │ .claude/approaches-on- │
   │                        │            │  trial/         copies │
   │                        │            │ docs/glossary/  copies │
   │                        │            │ PLAN, TODO, devlog,    │
   │  Master Copies         │            │ src/ … its own         │
   └────────────────────────┘            └────────────────────────┘
              ▲                                       │
              └───────── we read its repo ────────────┘
                         and take what it learned
```

Where each group lands, and which files are copies, is the delivery's
Local Map's
(`delivery/README.md` §1, *The groups and the tree*, and §2, *Three ways a file lands*).
How a change travels between this repo and a Backend Repo is Change,
in keeping knowledge's
(`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §3, *How a change travels*).

---

## 1. What is stated here

Two bodies of writing, neither of which ships. Each is made usable as
something in the delivery, and this pairing is what this repo is
built around. The Idea Models ship nothing either:

| stated | made usable |
|---|---|
| the concept (§1.1, *The concept*) | the Method Group (§2.1, *The Method Group*) |
| the conventions (§1.2, *The conventions*) | the Container Group (§2.3, *The Container Group*) |
| the Idea Models (§1.3, *The Idea Models*) | nothing |

### 1.1 The concept

Two texts of the layers: CBC design,
`knowledge/backbone-ideas/cbc-design.md`, for no one kind of system,
and CBC design, in CBC backend design,
`knowledge/problem-domain-ideas/cbc-backend-design/cbc-design-in-cbc-backend-design.md`,
what a backend adds.

- **Canonical here.** The two texts are the concept's canonical text.
  `concept/`, five chapters, `concept/00-cbc.md` first, is the text
  they were written from, kept as it stood then, and is what ships: a
  CBC Run's `docs/concept/` holds a copy. Whether
  it is retired, and what a Backend Repo's reader gets in its place,
  is open
  (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3, *The layers*, the Backend Kit's item 5).
  What a project repo may do to its copy is Change's
  (`knowledge/problem-domain-ideas/cbc-backend-design/change-in-cbc-backend-design.md` §2, *Changing a Kit Copy*). The concept changes only here, in the two texts. `concept/` changes only when a term it uses changes in them.
- **Imported once.** The chapters came from the archive repo,
  `system-design-method`, at its commit `fe0075d`. The copy there is
  a frozen snapshot, never a source.
- **Versioned as a whole**, not per chapter. It is at **v1**, and
  CHANGELOG's [Unreleased] holds a change that makes the next
  release v2 (ADR-0048). When its version moves is `CHANGELOG.md`'s
  header comment.
- **It demands nothing by itself.** A chapter cannot be run; the
  method can (§2.1, *The Method Group*).

### 1.2 The conventions

How work is done here, and why each rule is as it is. The manuals
that said it, under `docs/conventions/`, are rewritten into the
layers, `knowledge/`: each idea is a Backbone Idea or this repo's
Problem Domain Idea, with this repo's own Adapted Cases in `.claude/`
(`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`
§3, *The layers*). None of it is about correctness by construction:
the concept is about how a system is built, the conventions about how
a repo is kept.

### 1.3 The Idea Models

`docs/models/`: ideas any repo can adapt, their rules varying by repo
(`docs/models/idea-to-output.md` §2, *The kinds*): the Tiers Model
and the Idea-to-Output Model. The Agent Model's ideas moved to
`knowledge/backbone-ideas/how-an-agent-works.md`.

## 2. The delivery and the CBC Runs

What ships, by group. How each group lands in a CBC Run is the
delivery's Local Map, `delivery/README.md`. What stands on the
concept is the method, derived from it, and the playbook, checked
against it (§2.1, *The Method Group* and §2.4, *What does not ship*). This list is kept here: the chapters carry none
(`knowledge/backbone-ideas/one-home.md` §7, *What stands on a text*).

### 2.1 The Method Group

`delivery/method/`: the concept made usable. The Output Shapes the
method's Plan Step Gates read, under `.claude/shapes/`, and the
concept's and the method's Glossary Names, `docs/glossary/method.md`.
The method's two Agent Skills, cbc-framing and cbc-slice, are kept in
the layers, at
`knowledge/adapted-cases/cbc-backend-design/cbc-system-design/`,
and the birth copies them beside these (`delivery/README.md` §1, *The groups and the tree*). Each is written from CBC design, in
CBC backend design, as its understanding text says.

### 2.2 The Stack Group

`delivery/spring-postgres/`: the stack's Glossary Names,
`docs/glossary/stack.md`. The stack's three Agent Skills,
infra-establish, infra-serve and cbc-bootstrap, what one real Spring
and Postgres project taught, are kept in the layers beside the
method's two. The birth copies them only for a CBC Run on Spring and
PostgreSQL (`delivery/README.md` §1, *The groups and the tree*). Each
is written from CBC design, in CBC backend design, as its
understanding text says. A CBC Run on another stack takes no
`spring-postgres/` (`docs/conventions/exchange/` §3.4, *One group per file*, in git at `cd521300`).

### 2.3 The Container Group

`delivery/container/`: the conventions made usable. The plan's and
the glossary's Record Stubs, the convention Agent Skills
and Agent Rules, an Approach on Trial, and the shared
Glossary Names, `docs/glossary/container.md`. Which convention a
file belongs to is its Foundation Line. A project with no
correctness-by-construction in it would still want most of this,
which is why it is a group of its own.

### 2.4 What does not ship

`installs/`, `fills/` and `README.md`:

- **`installs/`** — how a CBC Run is seeded,
  `delivery/installs/pure-seed.md`. A CBC Run never sees it.
- **`fills/`** — the Delivery Fills, text written into a Newborn CBC Run's own files: the
  playbook's Plan Steps, into its `PLAN.md`. The playbook,
  `delivery/fills/cbc-run-pure-playbook.md`, is checked against
  concept v1.
- **`README.md`** — the delivery's Local Map.

### 2.5 The CBC Runs

A CBC Run builds a real system with what we gave it. We call a CBC Run by
its ordinal. It names itself at one of its Plan Steps, and until
then has only ours:

| ours | its own | where | state |
|---|---|---|---|
| CBC Run 1 | — | `~/IdeaProjects/cbc-pure-run` | frozen |
| CBC Run 2 | — | `~/IdeaProjects/cbc-pure-run-2` | idle since its Step 0 |
| CBC Run 3 | `never-oversold` | `~/IdeaProjects/cbc-pure-run-3` | idle since 2026-10-18 |
| CBC Run 4 | `safe-reservation-2` | `~/IdeaProjects/cbc-pure-run-4` | through Release, judged (ADR-0089) |
| CBC Run 5 | `event-tickets` | `~/IdeaProjects/cbc-pure-run-5` | through Release, judged (ADR-0089) |
| CBC Run 6 | `checkout` | `~/IdeaProjects/cbc-pure-run-6` | through Release, judged (ADR-0089) |
| — | `prepaid-balance` | `~/IdeaProjects/prepaid-balance` | brief done |

The last row is not a CBC Run. It is an Exploration Repo: a repo where one project idea is explored before anything is built (`.claude/understanding/explore-project-idea.md` §1, *Its Defined Terms*).

No CBC Run is read or delivered by today's way again (ADR-0091). A
CBC Run whose work resumes becomes a Backend Repo first; how is open,
its trigger the first CBC Run whose work resumes. How a change travels
between this repo and a Backend Repo is Change, in keeping knowledge's
(`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §3, *How a change travels*).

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
| The *settled snapshot* never moves past what was read, judged and acted on | `knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §3.2, *Read Copy Changes* | the judge-copy-changes Agent Skill, whose Stage 6 moves it last |
| An Agent Skill never spans two groups, and nothing that needs Spring, PostgreSQL, Maven or podman sits under `method/` | `docs/conventions/exchange/` §3.4, *One group per file*, in git at `cd521300`; it waits with the Backend Kit's files (`TODO.md`, the item "Bring the Backend Kit's waiting files to Change's way") | the tree: a group is a directory, so a misfiled file shows as a path |
| A Record Stub goes once, at birth, and is the Backend Repo's own after it | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3, *The layers*, the Backend Kit's item 4 | commit review |
| The five facts of every flow hold between this repo and its Backend Repos | (`docs/models/tiers.md` §3.5, *What holds on every flow*) | the read-copy-changes, judge-copy-changes and deliver-the-kit-update Agent Skills; the Backend Kit's change-a-kit-copy and take-the-kit-update |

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
CHANGELOG.md         record
devlog/              record
concept/             the concept: five chapters, 00-cbc.md first (§1.1)
knowledge/           the layers model, one folder per layer (ADR-0084)
├── backbone-ideas/  layer 1: the Backbone Ideas
├── problem-domain-ideas/
│                    layer 2: the Problem Domain Ideas, by Problem Domain
└── adapted-cases/   layer 3: the Backend Kit's Adapted Cases, by Problem Domain and group
docs/
├── adr/             record
├── glossary.md      record
├── models/          the Idea Models (§1.3)
└── baselines/       trial evidence withheld from CBC Runs (ADR-0035)
delivery/
├── container/       what a CBC Run is born into (§2.3)
├── method/          the method's Output Shapes and Glossary Names (§2.1)
├── spring-postgres/ the stack's Glossary Names (§2.2)
├── fills/           text written into a Newborn CBC Run's own files (§2.4)
├── installs/        how a CBC Run is seeded (§2.4)
└── README.md        the delivery's Local Map (§2.4)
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

The Glossary Names, and what each means, are `docs/glossary.md`.
