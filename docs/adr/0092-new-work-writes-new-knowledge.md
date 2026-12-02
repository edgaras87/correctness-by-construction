# 0092. New work writes new knowledge, and trials retire

Date: 2026-12-02
Status: Accepted (2026-12-02, the reviewer, at the opening of the New knowledge Plan Step; unchanged since). Supersedes 0058 but its decision 8 and the part of its decision 6 that keeps stages from earlier work; and 0069, its decision 2.

## Context

Work never done before started from an approach on trial (ADR-0058): a file drafted during its first use, judged at its close, and placed into a convention, kept on trial, or dropped. Two files ran it: approach-drafting, in both seats, and approach-evaluation, ours. Their idea was written nowhere else, and the rewrite into the layers needed it a home (`temp/rewrite-map.md` §10, *Shared questions*, QUESTION-7).

The layers already hold most of it. Change's arrow *fit* corrects any text the work shows wrong, and its arrow *lesson* raises what holds as far as it is true (`knowledge/backbone-ideas/change.md` §4, *The arrows*). The layers of knowledge named the state Knowledge on Trial, and nothing more.

The judging changed nothing. approach-evaluation judged three trials, model-placing, refinement and idea-reread, and each ended "kept on trial", none placed.

## Options considered

- **A Backbone Idea of trying a new way of working,** the map's plan. Rejected: its trial's life is what the layers already give, and the rest is how any new text is written.
- **The trial's life written into Change.** Rejected: Change says how knowledge moves between layers; a text's life before it moves is not its subject, and Change's open questions on a handed-over text keep their triggers.
- **An idea named Knowledge on Trial,** its definition moved into it. Rejected: it keeps a state, on trial, that the layers do not need.
- **Trials kept, with an Agent Skill of our own to judge them.** Rejected: three judgings placed nothing.
- **Approach on Trial kept as a narrower Name.** Rejected: one thing would have two Names, and the Name does not carry Knowledge on Trial whole.
- **The Adapted Cases named writing-new-knowledge or write-new-knowledge.** Rejected: each shares the idea's name. write-the-missing-text, start-new-work and draft-first-time-work were weighed too.

## Decision

1. **New knowledge is the idea of writing knowledge no text holds,** a Backbone Idea, `knowledge/backbone-ideas/new-knowledge.md`, with a Problem Domain Idea in keeping knowledge and in CBC backend design. An existing home comes first; a new text is written during the work; the human chooses the way; what is not known is written as open.
2. **No text is held on trial.** A new text is used once written, and corrected as every text is. Approach on Trial, Approach on Trial Stage and Knowledge on Trial are retired.
3. **Its Adapted Cases are cover-new-work,** an Agent Skill with its understanding text: ours in `.claude/`, and the Backend Kit's in layer 3, landing under `.claude/skills/`.
4. **A Backend Repo hands nothing over** for its own Adapted Case. How the Maintainer Repo finds one stays open in Change (`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §5, *Open questions*, question 5).
5. **approach-evaluation goes.** Two of its parts join New knowledge: an existing home first, and each piece placed by its subject. The rest is Change's, or not needed.

## Consequences

- The two files go, ours and the shipped copy, and their use notes stay in git, named in New knowledge's header.
- The other four files in `.claude/approaches-on-trial/` stay, our own Adapted Cases not yet in their shape; the folder keeps its name until it empties. TODO's items that would have evaluated auto-run and idea-reread give each its shape instead.
- The Backend Kit's lines that still name Approach on Trial change at the rename pass; `delivery/`'s glossaries and the Idea-to-Output Model, with their own Plan Steps.
- ADR-0058's and ADR-0069's statuses name this ADR.
