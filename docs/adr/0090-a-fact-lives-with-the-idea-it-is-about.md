# 0090. A fact lives with the idea it is about

Date: 2026-11-28
Status: Accepted (2026-11-28, in the session that decided TODO's item on joining facts; unchanged since)

## Context

Twice in the commit-plan manual's Plan Step, a rule about Plan Steps was written into the texts of commit sets: first into commit sets, then into both commit-plan Agent Skills. Decisions G and I moved each out (PLAN.md, that Plan Step's decisions E to I, in git at f82ffe5f). The reviewer saw both during the work. No check caught them.

One home said each fact has one home, not which (`knowledge/backbone-ideas/one-home.md` §3, *A fact and its home*). The slips kept one home: each rule was written once, in the wrong idea. The Change Walk follows what stands on a changed text, never the ideas that use it.

The plan kept no list of what was found along the way: a finding went to TODO when found (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*).

A walk of every idea was tried twice at a Plan Step's close, reading each idea's row in the layers document's §3.1 and §3.2, in keeping knowledge:

- at the commit-plan manual's close: 31 rows read, 2 texts opened, 4 touches; 1 was already found during the work, and 3 were already in the map's rows;
- at the close of the reread of the Problem Domain Ideas: 34 rows read against 10 ideas changed, 6 touches; 5 were placed in the reread's own fix commits, and 1 was held as a lesson.

The reread of the Problem Domain Ideas read every section of 21 ideas and asked each four questions. Its question 3 asked whether a section's subject is this idea's. TODO holds an item to draft it as an Approach on Trial, so it can run again.

## Options considered

- **One home per group of facts, an idea as one group.** Rejected: a rule is a fact, so one home already covers it. What was missing is which idea a fact belongs to.
- **The rule only in one home, in keeping knowledge.** Rejected: a fact can slip into the wrong idea in any Problem Domain.
- **Each fact noticed for another idea sent to TODO at once.** Rejected: a full TODO item for something the Plan Step's close may settle within the hour.
- **No list of noticed facts.** Rejected: a fact seen in the middle of the work is forgotten by the close.
- **A walk of every idea's row at each Plan Step's close,** the item's Idea, tried twice. Rejected by the reviewer: it costs a reading of every row, and its two tries found nothing new that needed a fix then.
- **A check of its own over the whole Maintainer Repo,** an Agent Skill or Agent Rule. Rejected: the reread already reads every section, so its question 3 does the same work.

## Decision

1. **A fact belongs to the idea it is about, and a rule is a fact too.** A fact that joins two ideas lives in the idea that uses the other. The idea used names none of its users, unlike what stands on it; where it leaves room for one, it says so in general words (`knowledge/backbone-ideas/one-home.md` §3, *A fact and its home*).
2. **A fact noticed for another idea is not a finding.** The open Plan Step keeps it in its Notes, under "Noticed for other ideas", with the idea it seems to belong to (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*).
3. **At the close, the Plan Step Gate places each noticed fact, or sends it to TODO.** No walk of every idea runs at the close.
4. **The reread's question 3 says it fully:** is a section's subject this idea's, or does it hold a fact of another idea, a rule included? It finds the slips no Plan Step noticed.

## Consequences

- PLAN.md's Plan Step Form takes the Notes line and the closing item.
- TODO's item for the reread's Approach on Trial makes its question 3 say it fully. TODO's item on joining facts leaves TODO.
- The Backend Kit's Plan Step Form, in `delivery/fills/cbc-run-pure-playbook.md`, is unchanged: on the reviewer's word, this is the Maintainer Repo's.
- A link nobody notices waits for the next reread. The reread has no trigger to run again until its Approach on Trial is drafted.
