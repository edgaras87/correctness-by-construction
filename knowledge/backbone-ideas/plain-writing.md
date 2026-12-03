# Plain writing

<!--
What it is: a Backbone Idea, bound to no Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.1, The Backbone Idea layer).
Its place in the repo: knowledge/backbone-ideas/ (ADR-0084).
Why it is an idea of its own: both Problem Domains work by it (temp/rewrite-map.md §10, Shared questions, QUESTION-7, in git at 2cb32800).
Its name: Plain writing, not Writing, which names an activity, not the subject, and which a search cannot find (PLAN.md, the writing manual's Plan Step, decision E).
Its first sources, input and not rules: the writing manual, docs/conventions/writing/README.md, deleted on 2026-11-28, its last state in git at d8b465fe: its opening; What it is for, without its lived history; §1; §2, but rule 9, which is Defined Terms' (PLAN.md, the writing manual's Plan Step, decision A); What this does not cover, as the neighbours below. The decisions behind them: ADR-0053; ADR-0075; ADR-0077; ADR-0079, its rule 10 part; PLAN.md, the writing manual's Plan Step, decision B, a heading with no number.
The evidence of the failure §2 names, seen in a Problem Domain's work: CBC Run 3, a Backend Repo when Backend Repos were called CBC Runs, wrote about 150,000 words of Markdown for 768 lines of production code, in long chained sentences, with coined words never defined. "Explain plainly" sat in its agent memory from 2026-09-20, and its records still came out in the voice of the Agent Skills it read. A polish pass after the fact cost it a Plan Step, and the voice was still not fixed. Its retrospective wrote a one-page Agent Rule on 2026-10-11 (CBC Run 3's RETRO D2), taken into the Maintainer Repo on 2026-10-15 (the writing manual, What it is for; ADR-0053).
The evidence for §4's item 5: CBC Run 3's retrospective named "costume", "weather" and "stage" as words to drop. For item 10: on 2026-10-29, 985 lines in 83 of the Maintainer Repo's 99 Living Text files ran past 72 characters (the writing manual, §2, rule 11; ADR-0077).
What stands on it: its Problem Domain Ideas, one for each Problem Domain. Each points here, and never retells it.
How it is edited:
- It gives no example from one Problem Domain's work.
- It names no file that carries its rules to the agent: that is each Adapted Case's.
- A trial, as in the layers of knowledge: a section's rules close it, in a last paragraph marked Rules, and govern that section.
-->

This document says how a text is written so that it can be read once: how it reads, never what it says. It names no Problem Domain: each Problem Domain Idea adapted from it says what its own repos write, and who reads it.

Its neighbours: where a fact is written, and how a text points at it, are one home's (`knowledge/backbone-ideas/one-home.md`); how a word given a meaning of its own is marked and defined is Defined Terms' (`knowledge/backbone-ideas/defined-terms.md`); the form of a commit message is commit messages' (`knowledge/backbone-ideas/commit-messages.md` §2, *What a commit message is*); which file carries a rule to the agent is agent files' (`knowledge/backbone-ideas/agent-files.md`).

## 1. Its Defined Terms

None is defined here.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Backbone Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Defined Term | `knowledge/backbone-ideas/defined-terms.md` §1, *Its Defined Terms* |
| Fact Reference | `knowledge/backbone-ideas/one-home.md` §1, *Its Defined Terms* |
| Instruction Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. Why plain writing

A text that must be read twice costs its reader twice. Long chained sentences and words coined but never defined make a reader ask for it simpler, again and again.

Knowing the lesson does not fix it. An agent writes in the voice of what it last read. A note to write plainly, kept where it is not read at the moment of writing, leaves the voice as it was. A polish pass after the fact costs a piece of work of its own, and the voice is still not fixed. So the rules bind as a text is written.

**Rules:**

- Every text is written to be read once.
- The rules bind as a text is written. A pass after the fact does not stand in for them.

## 3. What it governs

The rules govern every text written: chat answers, records, commit messages, comments.

History, the records that say what was true then, is not rewritten for its voice (`knowledge/backbone-ideas/one-home.md` §3, *A fact and its home*). The rules bind every new or changed line.

An Instruction Text may be dense. Its reader follows what it says, not how it says it. But an agent copies the voice it reads, so the rules say outright that they set the voice, and a text read does not.

Plain is the default for every kind of text. A kind of text gets another style only when plain has been shown to fall short there.

**Rules:**

- The rules govern every text written, and every new or changed line of it. History keeps its words.
- A text read, however dense, sets what is done, never the voice it is written in.
- A kind of text gets another style only once plain has been shown to fall short there, and the rules then name that kind and its style.

## 4. Why each rule

1. **The answer first.** A reader who stops after one line still has the point. The reasons are for the reader who asks.
2. **One idea a sentence.** A chained sentence has to be held whole before any of it makes sense.
3. **Labelled parts.** Dashes and semicolons hide how many parts there are. A list or a label shows the count.
4. **Numbers.** A definition asks the reader to imagine the case. A worked example with real numbers shows it, and shows a wrong rule as wrong.
5. **Plain words.** A metaphor has to be translated, and two readers translate it differently. A word taken from another trade, such as a theatre's stage, brings that trade's meaning with it.
6. **Names as labels.** A reference reworded points somewhere else. A word coined and never defined is a word the reader cannot check; how one is defined is Defined Terms' (`knowledge/backbone-ideas/defined-terms.md` §2, *Why it is marked*). A number local to one text carries its owner outside it, since the same number means something else in every text of its kind.
7. **What adds nothing.** Every extra sentence is one more thing to read before the point.
8. **What the reader holds.** A label the reader does not hold stops them, however plain the sentence around it. Item 6 keeps a label exact; this item makes sure it is understood. So a label, a section number or a Defined Term the reader may not know is said first in plain words.
9. **Section titles.** A title is read in every Fact Reference to its section, where the sentence already says the point. A title that states the point says it twice, and changes when the rule does. A subject is short, so a title of 30 characters or fewer is carried whole, never cut. A name is never cut to fit (item 6), so a title that must carry a long Defined Term may run past 30: the cap then asks for a shorter true title, and when none is found, the long one stands. It stands alone, since a reference shows no parent: *How a plan is written*, never *How*. A heading with no number is pointed at by its title alone, so the same holds for it. Three headings are not titles: a heading a form fixes, the same in every text of the form; a heading that names a stage of a set of instructions; and a numbered rule's bold lead.
10. **Edits.** A diff is read at every commit, for its change (`knowledge/backbone-ideas/commit-messages.md` §5, *Commit on the word*). A line rewrapped beside it hides the change among lines that did not need to move. Text is read rendered, or in an editor that wraps, so it needs no line width. A script that rewrites text is held to the same rule.

**Rules:**

- Lead with the answer. The reasons follow.
- Write short sentences, one idea each.
- Give each part of an argument its own line or label.
- Show a case with numbers.
- Use plain words, not metaphor.
- Write a name or a reference exactly. A number local to one text carries its owner outside it.
- Cut a sentence that can go without losing meaning.
- Before a label, a section number or a Defined Term the reader may not hold, say in plain words what it is.
- A section's title, numbered or not, names its subject: one noun phrase of 30 characters or fewer, in sentence case, a Defined Term in it keeping its capitals, standing alone, with no gloss after a dash or colon, joined by a comma, or in parentheses. Past 30, look for a shorter true title; when a Defined Term it must carry runs it past 30 and none is found, the long title stands. A heading a form fixes, a stage heading and a numbered rule's bold lead are not titles.
- An edit changes only the lines its change needs. Text has no line width.
- A script that rewrites text counts headings, references and code fences before and after, and changes nothing on a second run.

## 5. Open questions

None is open now. A question joins this list when work meets one, and leaves it once its answer is in the text above.
