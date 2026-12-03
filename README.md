# correctness-by-construction

The Maintainer Repo of one concept: **correctness by construction**,
the design principle that correctness is built into the structure of
a thing rather than tested in afterwards. A Maintainer Repo keeps the
understanding, and the kit that project repos work from
(`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`
§1, *Its Defined Terms*).

- **What it holds:** the understanding, in layers, under
  `knowledge/`. First the ideas bound to no kind of project, then
  each idea as one kind of project understands it
  (`knowledge/backbone-ideas/layers-of-knowledge.md` §3, *The
  layers*). The concept itself is two of them: CBC design, and CBC
  design in CBC backend design.
- **The Backend Kit:** what a backend project works from, written
  from those ideas: Agent Skills, Agent Rules, Output Shapes and the
  stubs of its records, at `knowledge/adapted-cases/cbc-backend-design/`.
- **Its repos:** a Backend Repo builds one real system by the concept.
  It is born with copies of the Backend Kit, takes newer copies by a
  Kit Update, and is read back from here
  (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md`
  §3, *How a change travels*). Six CBC Runs, born before 2026-11-29,
  built systems from this repo's older texts; none is delivered to
  again (ADR-0091). `ARCHITECTURE.md` §2.5, *The repos*, lists
  every repo.
- **Documents only:** nothing is built here, no application, no
  service, no Backend Repo.
- **What comes back:** a Backend Repo's changes to its copies are read
  here and judged. What holds beyond that repo goes into the Backend
  Kit, or up into the ideas (the same section).
- **Why it exists:** so its author's understanding improves in a
  recorded way instead of living in a head and scattered notes.

## Success criteria

- The concept's text here is its single canonical version: CBC design
  and its backend case, under `knowledge/`. The copy in the archive
  repo, `system-design-method`, is a historical snapshot.
- A change has travelled the whole way once: a Backend Repo's change
  to its copy read here, judged, and sent back to it in a Kit Update.
- At least one Backend Repo is born from the Backend Kit.
- Months-scale: the ideas are actually consulted and changed after a
  Backend Repo's work.

## Out of scope

- Running projects or experiments here: that is the Backend Repos'.
- A kit for a second Maintainer Repo: one would copy the parts it
  needs from this one, until three have lived
  (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`
  §5, *Open questions*, question 1).
- Everything in the archive repo, `system-design-method`, beyond the
  concept chapters taken from it (`ARCHITECTURE.md` §1.1, *The concept*).

## Project records

| Record | Where | What it answers |
|---|---|---|
| Plan | [PLAN.md](PLAN.md) | The Plan Step being worked, and what *done* means for it |
| Decisions | [docs/adr/](docs/adr/) — cited from other repos as `CBC ADR-nnnn` | Why is it built this way |
| Architecture | [ARCHITECTURE.md](ARCHITECTURE.md) | What is here, what ships, and what must stay true |
| Backlog | [TODO.md](TODO.md) | What's next, and what's known but not done |
| Backlog's talk | [TODO-CONVERSATION-MEMORY.md](TODO-CONVERSATION-MEMORY.md) | The talk that shaped each TODO item, on trial |
| Changelog | [CHANGELOG.md](CHANGELOG.md) | What changed per concept version, until the first Kit Update is sent |
| Devlog | [devlog/](devlog/) | What happened, the dead ends, where to resume |

A summary. Which records a repo keeps, and what each answers, is
records' list (`knowledge/backbone-ideas/records.md` §3, *The records*).

<!-- A line here is true now, and meant for someone arriving from
     outside. What changes weekly is TODO.md's; why is the ADRs'; how
     it went is the devlog's. A missing section is not an omission. It
     arrives when a Plan Step Gate makes it true, since the README says
     only what is already true.
     Why the form is as it is: (records, knowledge/backbone-ideas/records.md
     §9, The README). -->
