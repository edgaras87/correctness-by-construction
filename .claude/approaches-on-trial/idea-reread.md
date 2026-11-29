# Idea reread

**On trial.** How ideas under `knowledge/` are read again, to check that each sits rightly in its layer. Drafted on 2026-11-28 from one run, the Plan Step "Reread the Problem Domain Ideas". First evaluated on 2026-11-29, after two uses.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Backbone Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Change Walk | `knowledge/problem-domain-ideas/keeping-knowledge/one-home-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Plan Step | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## What it is for

So that a Problem Domain Idea holds only what belongs in it: what holds in its Problem Domain and differs from the other, under its own subject, each limit set by a source (`knowledge/backbone-ideas/layers-of-knowledge.md` §3.2, *The Problem Domain layer*). Texts drift from this as they are written. The one run read 21 Problem Domain Ideas and found 29 findings.

It also finds a fact written into the wrong idea that no Plan Step noticed (`knowledge/backbone-ideas/one-home.md` §3, *A fact and its home*).

## When it opens

- **At a Plan Step's close,** when the Plan Step wrote or rewrote a Problem Domain Idea. Its Plan Step Gate names this Approach on Trial at the opening, and the ideas it reads.
- **When the reviewer asks** for a reread of all the ideas, or some.

## Stages

### 1. Scope

The reviewer says which ideas are read: all of them, or those one Plan Step wrote. Each Backbone Idea in scope is read with all its Problem Domain Ideas. The agent reads, with no delegations.

### 2. Read

Idea by idea. The Backbone Idea is read whole, then each of its Problem Domain Ideas whole, side by side. A pair read together shows what truly differs. A Problem Domain Idea adapted from no Backbone Idea is read alone.

Each section is asked four questions:

1. Is it understanding of what holds, or an account of what happened?
2. Does it hold what differs in this Problem Domain, not what its Backbone Idea already holds? For an idea adapted from no Backbone Idea: can it be said without this Problem Domain's details?
3. Is its subject this idea's, or does it hold a fact of another idea, a rule included? An idea that names another idea's moment, as its user, does not hold that idea's fact (`knowledge/backbone-ideas/one-home.md` §3, *A fact and its home*).
4. Does a source set each limit it states?

### 3. List

Every finding goes into `temp/<the ideas read>-reread.md`, under its Backbone Idea, before any fix, even for one text (*Ways rejected*). Each names its file, section and quote, the question it answers, and the agent's recommendation. A Backbone Idea with nothing found says so. The list for one Backbone Idea is a commit before its findings are decided.

### 4. Decide

The reviewer decides each finding, one at a time. Its ending is written under it.

### 5. Fix

One Backbone Idea's fixes are one commit, or a few. Each changed text runs the Change Walk (`knowledge/problem-domain-ideas/keeping-knowledge/one-home-in-keeping-knowledge.md` §4, *The Change Walk*). A fix that reaches an agent file gets a follower commit of its own. Then the next Backbone Idea is read.

### 6. Close

The findings file is deleted, since git keeps it. The findings are counted by script, and the count goes to the Plan Step Gate item and the devlog. A lesson about how ideas are written goes to TODO, or to the text it teaches.

## Not known yet

- **Whether the questions fit a Backbone Idea.** Three runs asked them of Problem Domain Ideas only. The next run that reads a Backbone Idea asks them of it too.
- **Whether an Adapted Case is checked the same way.**
- **When all the ideas are read again.** No trigger is set.

## Ways rejected

- **The findings in the chat, with no file.** Nothing is kept if the session ends midway.
- **A subagent reads.** The one run chose no delegations. A reader handed the questions tends to confirm them.

## Settled when

The evaluation at its tenth use, counting the run it was drafted from, changes nothing, and at least one use was on a Backbone Idea.

## Uses

*This repo, the retrospective manual's Plan Step, 2026-11-28.* Read one Problem Domain Idea, looking back, in CBC backend design, alone: 4 findings, 3 fixed and 1 stood. Taught: an idea with no Backbone Idea is read alone, with question 2 changed (`ffd99576`); and question 3 can mistake a borrowed moment for a slip, as with P3. Still not known: whether a list file is worth it for one text.

*This repo, the writing manual's Plan Step, 2026-11-28.* Read one Backbone Idea, plain writing, whole, with its two Problem Domain Ideas side by side: 3 findings, all fixed. Taught: question 2 found two lines that retold the Backbone Idea, though stage 2 had planned each idea as what differs; the questions were asked of the Problem Domain Ideas only. Still not known: whether the questions fit a Backbone Idea.

*This repo, the shapes manual's Plan Step, 2026-11-29.* Read one Backbone Idea, Output Shapes, whole, with its one Problem Domain Idea beside it, the four questions asked of the Backbone Idea too: 7 findings, 2 in the Backbone Idea and 5 in the Problem Domain Idea, all fixed. Taught: questions 3 and 4 each found one in the Backbone Idea, and question 2 fit it, asked as "does it hold anything only one Problem Domain holds?"; a Problem Domain Idea drafted right after its Backbone Idea still retold it, or another idea, in 3 places (S4 to S6). Still not known: whether an Adapted Case is checked the same way.

*This repo, the concept split's Plan Step, 2026-11-29.* Read one Backbone Idea, CBC design, whole, with its one Problem Domain Idea beside it, the four questions asked of both: 6 findings, 1 in the Backbone Idea and 5 in the Problem Domain Idea, all fixed. Taught: question 2 found 5 retellings in a Problem Domain Idea written to keep a source's words whole, as the shapes run found 3 in one drafted right after its Backbone Idea; question 4 found a word made general that changed a claim, "care" for code review. Still not known: whether an Adapted Case is checked the same way.

---

## Decisions

- ADR-0090 — question 3 asks for a fact of another idea, in place of a walk of every idea at each Plan Step's close
