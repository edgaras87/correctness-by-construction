# Looking back, in CBC backend design

<!--
What it is: a Problem Domain Idea of CBC backend design, the Backend Repos' Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.2, The Problem Domain layer). Still a draft and a trial: practice changes it.
What it stands on: no Backbone Idea. Only CBC backend design works by it; the Maintainer Repo has never looked back (temp/rewrite-map.md §10, Shared questions, QUESTION-7, in git at 2cb32800). It goes up to layer 1 when a second Problem Domain works by it.
What stands on it: the Backend Kit's two Adapted Cases for looking back, whose Instruction Texts are the retrospective and apply-retrospective Agent Skills, each beside its Adapted Understanding Text: knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/looking-back/retrospective/ and knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/looking-back/apply-retrospective/.
Its place in the repo: knowledge/problem-domain-ideas/cbc-backend-design/ (ADR-0084). It is kept in the Maintainer Repo, and never copied to a Backend Repo.
Its first sources, input and not rules: the retrospective manual, docs/conventions/retrospective/README.md, deleted on 2026-11-28, its last state in git at d53123af: its opening; What it is for; §1 to §4, with their stories, devlog 2026-10-15 and devlog 2026-10-29.
The decision behind them: ADR-0054.
The evidence, seen in its Problem Domain's work: CBC Run 3, a Backend Repo when Backend Repos were called CBC Runs. Its plan ended on a section of five questions, to fill at the project's end. It stopped before Release, so the section's moment never came. The look back happened only because the human asked, and did more than the section asked: it walked the parts in the order they were built, backed each finding with a quote or a count, decided one thing at a time, and changed nothing; a Plan Step after it applied the lessons (CBC Run 3's RETRO D23 and D24). CBC Runs 4, 5 and 6 each ran both Plan Steps, deciding 12, 19 and 10 lessons, and applying them in 17, 17 and 12 commits (temp/reading-run-4-2026-11-26.md, temp/reading-run-5-2026-11-26.md, temp/reading-run-6-2026-11-26.md).
How it is edited: a trial, as in the layers of knowledge: a section's rules close it, in a last paragraph marked Rules, and govern that section.
-->

This document is looking back in the Backend Repos' Problem Domain, CBC backend design: how a Backend Repo that has finished building looks back, and what it changes because of it. No other Problem Domain works by it yet, so it is adapted from no Backbone Idea (`knowledge/backbone-ideas/layers-of-knowledge.md` §3.2, *The Problem Domain layer*). The Backend Kit's two Adapted Cases for looking back are written from this document.

Its neighbours: the records a Backend Repo keeps, and when each is opened, are records' (`knowledge/problem-domain-ideas/cbc-backend-design/records-in-cbc-backend-design.md`); how a Commit Plan is written is commit sets' (`knowledge/backbone-ideas/commit-sets.md`); how a Backend Repo changes a Kit Copy is Change knowledge's (`knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md`).

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Agent Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Backbone Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Commit Plan | `knowledge/backbone-ideas/commit-sets.md` §1, *Its Defined Terms* |
| Copy Change | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Entry File | `knowledge/backbone-ideas/how-an-agent-works.md` §1, *Its Defined Terms* |
| Instruction Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Kit Copy | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Plan Step | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |
| Plan Step Gate | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. What it is for

A Backend Repo learns while it builds. Looking back writes what it learned down, each lesson with an example and a place to land, so that it reaches the next Backend Repo. A look back bound to the project's end never comes for a Backend Repo that stops before its end. And a list of questions holds no way of working.

**Rules:**

- Looking back is work of its own, with a way of working, opened when the Backend Repo has finished building, before its release.

## 3. Two Plan Steps

Looking and changing are kept apart. A look back that may fix what it finds starts fixing the first thing, and stops looking. But if nothing is changed, the Backend Repo is released with records it has already shown could read better. So a second Plan Step applies the lessons, before the release. Applying takes many commits, so it opens a Commit Plan before any change (`knowledge/backbone-ideas/commit-sets.md` §3, *The Commit Plan*).

**Rules:**

- The look back is one Plan Step, and changes nothing.
- Applying its lessons is a second Plan Step, before the release. It opens a Commit Plan before any change.

## 4. How the look back decides

The look back walks the Backend Repo part by part, in the order its parts were built. The human decides; the agent reads, measures, proposes and writes.

Some questions are asked as each part is read. They are prompts, not the method:

- which Plan Steps took longer or shorter;
- what needed to happen earlier;
- what was tried and dropped;
- what had no home;
- which Plan Step Gate items caught nothing;
- and the Entry File read top to bottom, its only re-reading (`knowledge/problem-domain-ideas/cbc-backend-design/agent-files-in-cbc-backend-design.md` §3, *The Entry File*).

**Rules:**

- Every finding has an example from the Backend Repo: a quoted line, a file and line number, or a count. No example, no finding.
- Every decision says where it lands, in a place the next Backend Repo starts from: an Agent Skill, an Agent Rule, the playbook, a template an Agent Skill is filled from, or the human's local instructions to the agent. "Remember to" is not a place, and a lesson that lands nowhere is repeated.
- No decision without something that went wrong. A rule drafted with nothing to fix is dropped.
- Choices are shown on real text: the variants of a name applied to real lines, not argued in the abstract.
- The human's corrections are kept. The agent's first version stays, as considered and rejected, with the reason.
- One decision is decided at a time.

## 5. How the lessons are applied

Applying improves what the Backend Repo hands over, without changing what it proved.

**Rules:**

- Apply what improves what the Backend Repo hands over: a plainer sentence, a fact kept once and linked.
- What changes how a Plan Step runs waits for the next Backend Repo. This one's Plan Steps are closed.
- A lesson that lands in a Kit Copy is made there as a Copy Change, even one only the next Backend Repo uses: a Kit Copy left as it is keeps saying the old thing (`knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §2, *Changing a Kit Copy*). A lesson only the Maintainer Repo can land stays in `RETRO.md`, read back from main.
- History is never touched (`knowledge/backbone-ideas/one-home.md` §3, *A fact and its home*). A record that later Plan Steps were built on changes only by a dated revision entry.
- New proof is not this Plan Step's. A test written now was never seen to fail, so it proves nothing yet. A gap found here is listed, and the human decides whether it earns a Plan Step of its own.
- The order of the commits follows influence. Removing repeats goes before rewriting, so no text is polished and then deleted. Owners go before the records that summarize them, the README last of these. The plain-words rewrite comes after all of them.
- A fresh reader checks each rewrite against the old text. The writer reads what they meant, not what is on the page.
- Tests are counted from this Backend Repo's reports only. A report folder can keep files from earlier Backend Repos.
- A tool that edits text is checked on what it must not touch, not only on what it changed (`knowledge/backbone-ideas/plain-writing.md` §4, *Why each rule*, item 10).

## 6. The look back's record

The look back keeps one record, `RETRO.md`, at the Backend Repo's root. It holds every decision, the experiments, and what was set aside for later. After the second Plan Step, it holds a row per decision saying what happened to it. Once the Backend Repo is released it is history: the next Backend Repo starts from where the decisions landed, not from `RETRO.md`.

**Rules:**

- One `RETRO.md` per Backend Repo, at its root.
- Each decision in it names where it lands, what was rejected, and its example.
- After the second Plan Step, each decision has a row saying what happened to it: applied, partly applied, or for the next Backend Repo only.
- Once the Backend Repo is released, `RETRO.md` is history.

## 7. Open questions

None is open now. A question joins this list when work meets one, and leaves it once its answer is in the text above.
