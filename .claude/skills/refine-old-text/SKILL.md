---
name: refine-old-text
description: Bring text written before a rule up to that rule, in Refinement Rounds that each read, list, decide and fix before the next reads. Use when the reviewer asks for a refinement, or a TODO item plans one.
---

# Refine Old Text

Brings old text up to rules written after it. Nothing changes until the reviewer has ended each finding; then the text is fixed by a Commit Set written from the list.

Why each stage is so: `.claude/understanding/ways-of-working/refine-old-text.md`.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Commit Plan | `knowledge/backbone-ideas/commit-sets.md` §1, *Its Defined Terms* |
| Commit Set | `knowledge/backbone-ideas/commit-sets.md` §1, *Its Defined Terms* |
| Fact Reference | `knowledge/backbone-ideas/one-home.md` §1, *Its Defined Terms* |
| Finding Kind | `.claude/understanding/ways-of-working/refine-old-text.md` §1, *Its Defined Terms* |
| Foundation Check | `.claude/understanding/one-home/foundation-check.md` §1, *Its Defined Terms* |
| Living Text | `knowledge/backbone-ideas/one-home.md` §1, *Its Defined Terms* |
| Plan Step | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |
| Refinement Layer | `.claude/understanding/ways-of-working/refine-old-text.md` §1, *Its Defined Terms* |
| Refinement Round | `.claude/understanding/ways-of-working/refine-old-text.md` §1, *Its Defined Terms* |

## When

- The reviewer asks for a refinement, or a TODO item that plans one comes due.
- The refinement is a Plan Step of its own. Its Notes list this Agent Skill's stages.

## What it reads

- Living Text, against the rules its Finding Kinds name.
- Text another TODO item already plans to rewrite is read too, and fixed in the same pass.
- Left out: `docs/baselines/`, frozen on purpose, and text in `temp/` that another repo wrote.

While it runs, its file is `temp/refinement-<date>.md`. The file holds the data; this Agent Skill says how it is made.

## Stage 1 — group the Finding Kinds

1. Collect the Finding Kinds from the TODO items that asked for the refinement.
2. Put each in a Refinement Round. Start from three, by what a fix does to the text:
   1. **makes a line true;**
   2. **moves or removes text;**
   3. **rewords what stays.**
3. Leave out a Refinement Round with no Finding Kind. A Finding Kind that fits none gets a Refinement Round added or changed, so that no round's fixes are undone or wasted by a later one.
4. Create the file with the Finding Kinds and their Refinement Rounds, and why any round differs from the three.
5. The reviewer confirms the Finding Kinds and their Refinement Rounds.

## Stage 2 — list the files

1. List every file of Living Text the refinement reads in the file, by Refinement Layer, with counts.
2. Set the Refinement Layers from the tree, in an order that puts a source before what derives from it.
3. Each file falls in exactly one Refinement Layer. A file that fits none widens a layer or adds one, and the file says so.
4. The reviewer confirms the Refinement Layers.

Stages 3 to 8 run once for each Refinement Round, in order.

## Stage 3 — check the rules

1. Before the round reads, find each doubt about a rule among its Finding Kinds: from the reviewer, or from a TODO item that names the rule or the text it stands on. Search TODO for each rule's name and its source's path. Before a later round, read only what changed since the last: a rule moved or rewritten, or a TODO item that now names it.
2. Read a doubted rule whole, with the text it stands on. Fix a gap, or a line nobody means any more, in that text; the Foundation Check carries the fix to what derives from it.
3. Where the doubt is about what a rule does to text, also try the rule on a sample from the files' list. The reviewer judges the result.
4. A text in doubt may be gone through section by section. Before a fix adds anything, look for the place that should already do the job. Judge each fix before the next, on four questions:
   1. **Maintenance:** does a change to this subject now touch fewer places?
   2. **Readability:** does a reader find what they came for faster?
   3. **Future-proofing:** does it make the next change easier?
   4. **Complexity:** does it add more than it removes?

   The verdict is kept, changed or reverted, with numbers before and after where they exist.
5. Land every fix before the round reads, each in a commit of its own. The file says, for each rule, whether it was in doubt and how its check ended.

## Stage 4 — read

1. Read each Finding Kind on its own. The Finding Kinds of one round can be read side by side. Most read each file whole; one home also needs a sweep across files.
2. A finding names the rule the text breaks. Text that meets its rules stays, even when it could be said better.
3. Change no rule while the round reads against it. A finding against a rule waits in the list like any other.
4. Fix nothing during the read.
5. Check each finding against the tree before listing it. Each says how it stands: checked, resting on the reader, or uncertain.

## Stage 5 — list the findings

1. Write the findings into the round's section of the file, by Refinement Layer, in the order the work takes them. Each is FINDING-n, numbered on across the rounds, and says:
   - where: the path, and lines;
   - what the rule says, and what the text says;
   - how it stands;
   - why the text breaks the rule, one of three: it is older than the rule; the checks at the change missed it, naming the check; or the rule is unclear or wrong.
2. A finding of the second or third cause carries a lesson, to the check or the rule it names, at the Plan Step's close.
3. A finding that needs the reviewer's choice beyond "fix it" gets a DECISION-n: the options, a recommendation, and the findings that rest on it.

## Stage 6 — decide

1. Show the reviewer the round's whole list before any finding is decided.
2. Each finding gets one ending:
   - **fixed**, its line naming the commit;
   - **stands by a decision**, naming the DECISION-n or the call;
   - **declined**, with the reason;
   - **moved** to a TODO item.
3. Never delete or renumber a finding while the file lives.

## Stage 7 — work the findings

1. Work the round's findings as one Commit Set, its Commit Plan written from the list. Group the commits:
   - **each shared fact first:** its home and every copy in one commit. A copy a Fact Reference can replace becomes one: a deletion, not a rewrite;
   - **then each file once:** all its findings in one edit.
2. Before fixing a finding, read its ending from the decisions and the agent's calls together. The finding's own entry still reads as its reader proposed.
3. Each commit names its findings, and goes through the Foundation Check.
4. A finding whose fix changes how a rule works, not only its words, is a design change. Make it inside the refinement, as a Commit Plan of its own, as soon as the reviewer decides it, before the round's other decisions. Never change a rule the round reads against. A change with a goal of its own, too big for one Commit Plan, is a Plan Step of its own.
5. Once the work is done, the round's section names each finding's commit, drawn from `git log`.

## Stage 8 — close the round

1. Read again all the text the round covers against its Finding Kinds, held to the rule for a finding, not only the changed text. List and decide what the read finds, like any finding.
2. The round's section counts:
   - findings in text the round changed, and in text it did not;
   - findings by cause: older than the rule, missed at the change, the rule unclear;
   - how many the reviewer took, and how many were declined as taste.
3. Collapse the round's findings: each list becomes one line naming the commit that last holds it whole. Keep the setup, the decisions, the counts and anything left for a later round.

## Stage 9 — the last read

1. After the last round, read everything against every Finding Kind, each on its own, in one read with no fixes between.
2. List what it finds by Refinement Round, then by Refinement Layer.
3. Work it as one Commit Set written from that list. Where findings of two rounds touch the same lines, the edit takes them in round order.
4. Read everything again, until a read finds nothing that breaks a rule.

## Stage 10 — the close

1. Delete the file in a commit of its own. The devlog names that commit, so the file can be read from git.

## Gates

- Every finding of every round has its ending, and each fixed one names its commit.
- Each round's section shows from the files' list that it covered every file.
- The last read found nothing that breaks a rule.
- Each finding's lesson has gone to the check or the rule it names.
- The file is gone, and the devlog names the commit that deleted it.

---

## Decisions

- ADR-0080 — *What it reads*: text another TODO item already plans to rewrite is read here
