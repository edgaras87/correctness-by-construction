# How an agent works, in keeping knowledge

<!--
What it is: a Problem Domain Idea of keeping knowledge, the Maintainer Repo's Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.2, The Problem Domain layer). Still a draft and a trial: practice changes it.
What it stands on: knowledge/backbone-ideas/how-an-agent-works.md, the Backbone Idea it is adapted from. It adapts that document, and never retells it.
What stands on it: this repo's own Adapted Cases, written mostly from it (knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md §3.4, The layer of a repo's work).
Its place in the repo: knowledge/problem-domain-ideas/keeping-knowledge/ (ADR-0084).
Its first source, input and not rules: the Agent Model, docs/models/agent.md, deleted on 2026-11-27, its last state in git at 703ff7ca: §1's last line.
How it is edited: a trial, as in the layers of knowledge: a section's rules close it, in a last paragraph marked Rules, and govern that section.
-->

This document is how an agent works in the Maintainer Repo's Problem Domain, keeping knowledge: how the Maintainer Repo meets the channels. The parts, the channels and the claims are how an agent works's (`knowledge/backbone-ideas/how-an-agent-works.md`).

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. The same channels

The Maintainer Repo writes two sets of rules: the Backend Kit, for the Backend Repos, and its own Adapted Cases, which it works by. Its agent meets the same channels as a Backend Repo's (`knowledge/backbone-ideas/how-an-agent-works.md` §3, *The channels*).

What differs is when a miss is seen. Here the reviewer reads each commit at its boundary (`knowledge/backbone-ideas/commit-messages.md` §5, *Commit on the word*). So a rule that did not reach the agent shows in the session, and is told there. In a Backend Repo it shows only when the Maintainer Repo reads the Backend Repo back.

## 3. Open questions

None is open now. A question joins this list when work meets one, and leaves it once its answer is in the text above.
