# Refine Old Text, in this repo

<!--
What it is: the Adapted Understanding Text of this repo's own Adapted Case for refining old text, at layer 4 (knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md §3.4, The layer of a repo's work). It says why its Instruction Text is as it is.
What it stands on: no idea under knowledge/ yet (§10). It is new knowledge for this repo's own work (knowledge/problem-domain-ideas/keeping-knowledge/new-knowledge-in-keeping-knowledge.md §2, Where it is written).
What stands on it: .claude/skills/refine-old-text/SKILL.md, its Instruction Text, an Agent Skill.
Its place in the repo: .claude/understanding/ (ADR-0084). It never loads; it is read when its Instruction Text changes.
Its first source, input and not rules: .claude/approaches-on-trial/refinement.md, deleted on 2026-12-02, its last state in git at 2a084713.
The cases behind its lines: the first refinement, 2026-10-18 to 2026-11-02, three Refinement Rounds and a last read, its file in git at 55e2bd0^:temp/refinement-2026-10-18.md; the eval of 2026-09-30 to 2026-10-02, a refinement before the name, 68 findings and 10 decisions, its file in git at 19f1d7b^:temp/eval-2026-09-30.md; CBC Run 3's RETRO D2, records written in the method's voice though its memory said to explain plainly.
-->

This text says why this repo refines old text the way its Agent Skill does. What each rule a refinement reads against says, and why, is that rule's own home. How a fact's copies are kept together is one home's (`knowledge/backbone-ideas/one-home.md`). How the work's commits are planned is commit sets' (`knowledge/backbone-ideas/commit-sets.md`). The check on one change at its commit is the Foundation Check (`.claude/rules/foundation-check.md`). Reading a Backend Repo is Change knowledge's (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §3.2, *Read Copy Changes*).

## 1. Its Defined Terms

- **Finding Kind:** one rule a refinement reads against, and the findings it makes. Written as what a finding of it is, the rule, and its Refinement Round.
- **Refinement Layer:** a set of files a refinement lists together. Refinement Layers go in an order that puts a source before what derives from it.
- **Refinement Round:** the Finding Kinds whose fixes do the same kind of thing to the text, read and fixed together before the next Refinement Round reads.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Adapted Understanding Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Agent Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Backbone Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| CBC Run | `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md` |
| Commit Plan | `knowledge/backbone-ideas/commit-sets.md` §1, *Its Defined Terms* |
| Commit Set | `knowledge/backbone-ideas/commit-sets.md` §1, *Its Defined Terms* |
| Fact Reference | `knowledge/backbone-ideas/one-home.md` §1, *Its Defined Terms* |
| Foundation Check | `.claude/understanding/one-home/foundation-check.md` §1, *Its Defined Terms* |
| Instruction Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Output Shape | `knowledge/backbone-ideas/output-shapes.md` §1, *Its Defined Terms* |
| Paths Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Plan Step | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. Why a refinement

A rule guards new and changed text only. Text written before the rule is rewritten in work of its own (`.claude/rules/writing.md`, *Where it applies*). A refinement is that work.

Without it, old text keeps the habits a rule was written to stop, and the agent copies what it reads. CBC Run 3's records came out in the method's voice, though its memory said to explain plainly (CBC Run 3's RETRO D2).

Text another TODO item already plans to rewrite is read in the same pass. Read once against every rule, it is not read twice. The first refinement's Refinement Round 3 did a plain rewrite a TODO item held, and the item kept only what no Finding Kind asked (ADR-0080).

## 3. The Refinement Rounds

Each Refinement Round reads, lists, decides and fixes before the next one reads. So it reads the text as the round before left it, and the reviewer never decides a finding on text a later round deletes. The extra reads cost the agent; they save the reviewer's time.

The three starting rounds follow what a fix does to the text. A wrong line is not worth moving or rewording, so lines are made true first. A retelling that becomes a Fact Reference goes, so it is not reworded first. So: make true, then move or remove, then reword. They were drawn from the first refinement's 8 Finding Kinds.

## 4. The Refinement Layers

A fix in a source can change what is right in every file that derives from it. So files are listed sources first, and each Refinement Round's findings are listed in that order.

The first refinement used six Refinement Layers: the conventions manual, the project-recording manual with its list of records, the other manuals and the concept chapters, `ARCHITECTURE.md` with `README.md` and the records, our Agent Skills and Agent Rules, and `delivery/`. The manuals are gone since the rewrite into the layers. So the Agent Skill keeps only the rule, and each refinement sets its own Refinement Layers from the tree it reads. A new list written now would be a guess, ahead of the work (`knowledge/backbone-ideas/new-knowledge.md` §4, *Writing during the work*).

## 5. The rules checked first

A wrong rule makes every finding against it wrong. So each rule is checked before its round reads, not once at the start. In the first refinement, a TODO item came due just before Refinement Round 2, and its fix would have moved the rules two of its Finding Kinds stand on, in the middle of the read (devlog 2026-10-25).

A text a rule stands on may be fixed section by section. The first try at the conventions manual added a section that repeated what its opening already did. So a fix in place comes first, and each fix is judged on four questions before the next (devlog 2026-10-19).

## 6. A finding and its rule

A reader asked to look always finds something to change. So a finding names a broken rule, and text that meets its rules stays, even when it could be said better. This matters most where the rule is about how text reads.

Each Finding Kind is read on its own, so nothing else takes the reader's attention. A rule stays as it is while a round reads against it: changed halfway, everything read before would be read again. Nothing is fixed during the read: one fix in a source can change what is right in every file derived from it, and the whole list shows those chains first.

A finding is checked against the tree before it is listed. In the eval, six readers each read one area. A section two of them called wrong and right became one finding.

A finding's cause says where its lesson goes. One older than its rule teaches nothing. One the checks at a change missed, or one that shows the rule unclear, points back at that check or that rule.

## 7. The work as one Commit Set

One Commit Plan for each Refinement Layer would have opened most files two or three times, and left a shared fact's copies disagreeing between layers. So a round's findings are worked as one Commit Set, each shared fact first, then each file once (devlog 2026-11-01).

The Commit Set written from the list held, in the first refinement's last read: all 385 findings ended. Its close named the commits added and dropped, and one finding planned and never landed, found when each finding's commit was drawn from `git log` (`0f8544e`). So each finding's commit is named once the work is done.

A finding's ending is read from the decisions and the agent's calls together before it is fixed. In the first refinement, four findings were worked from their entries against a later call (devlog 2026-11-01).

## 8. A design change inside

A finding can show that a rule's way of working is wrong, not only its words. In the first refinement, DECISION-1 asked what "manual" means in a CBC Run, and the answer changed how first-time work is done. The refinement had stopped the day before for a redesign that proved to be its own rule check. So a design change is made inside the refinement, as a Commit Plan of its own, and the refinement does not stop for it (`8c9aadf`).

## 9. The close of a round

Every text a round covers is read again at its close, not only the changed text: a fix in one file can make an unchanged line in another wrong.

Then the round's findings collapse to one line each list. After Refinement Round 1, the file held 1,639 lines, 1,450 of them closed findings the next round would not read; collapsed, it held 390 (`a629f52`).

The last read, after the last round, catches a later round breaking an earlier one's work: a reworded line no longer true, a Fact Reference reworded wrong. It runs until a read finds nothing, and the rule that a finding needs a broken rule is what makes it end. In the first refinement, the read again was skipped once, for budget, and the rule stands (`765de0b`).

## 10. Why no idea above

Refinement has run once, in one Problem Domain. A new text names its own work, and is made general only by a lesson (`knowledge/backbone-ideas/new-knowledge.md` §6, *What a new text holds*). So no Backbone Idea or Problem Domain Idea of refinement is written. Weighed: an idea at layer 1 or 2, the rewrite map's plan, which would write a general idea from one use.

An Agent Skill holds it, since a refinement starts with an action: the reviewer asks for one, or a TODO item plans one. No path marks that moment, so a Paths Rule does not fit (`knowledge/backbone-ideas/agent-files.md` §7, *Agent Skills and Agent Rules*).

## 11. Open questions

Each is answered when work reaches it: its answer goes into the text above, and the question leaves this list.

1. **Whether the order holds:** the first Refinement Round of the next refinement tests its Refinement Layers; its last read, whether the rounds were worth their reads. Its trigger: the next refinement.
2. **When a refinement comes again:** a new rule, or a count of rules since the last. Its trigger: a rule added after the rewrite into the layers, or the rewrite's close.
3. **Whether the three Refinement Rounds hold:** drawn from one refinement's 8 Finding Kinds. Wiring, which adds missing links, fitted Refinement Round 1; whether other added text fits is still to see. Its trigger: a Finding Kind that fits none of the three.
4. **Whether the full reads again paid:** the counts of findings in unchanged text decide whether a narrower read would do. In the first refinement, 54 of the last read's findings were older than their rule, in text earlier reads had left; its read again was skipped, so it gave no count. Its trigger: the next refinement's round closes.
5. **Whether a design change in place belongs to every Plan Step:** a refinement alone has lived it (§8). A draft of it into the plan's form, ours and a CBC Run's, was undone before its commit. Its trigger: a Plan Step that is not a refinement meets a design change.
6. **Whether the refinement's file needs an Output Shape:** it borrows the eval's form. Its trigger: the next refinement's file, which an Output Shape would be read against.
