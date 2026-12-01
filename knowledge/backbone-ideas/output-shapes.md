# Output Shapes

<!--
What it is: a Backbone Idea, bound to no Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.1, The Backbone Idea layer).
Its place in the repo: knowledge/backbone-ideas/ (ADR-0084).
Why it is an idea of its own: it can be said without a Problem Domain's details, though only CBC backend design adapts it so far (knowledge/backbone-ideas/layers-of-knowledge.md §3.1, its Rules; PLAN.md, the shapes manual's Plan Step, decision E).
Its name: Output Shapes, its Defined Term, as Defined Terms is named (PLAN.md, the shapes manual's Plan Step, decision D).
Its first sources, input and not rules: the shapes manual, docs/conventions/shapes/README.md, deleted on 2026-11-29, its last state in git at d53123af: its opening; What it is for, without its case; §1; §2; §3, but its folder; §4.2's first paragraph; §5.2; What this does not cover, as the neighbours below. The Idea-to-Output Model, docs/models/idea-to-output.md: §2, Output Shape; §3.1, governs. The Backend Kit's shapes-lifecycle Agent Rule, delivery/container/.claude/rules/shapes-lifecycle.md, in git at bf20032e: its opening, the Governs line. The decisions behind them: ADR-0035; ADR-0037; ADR-0052; PLAN.md, the shapes manual's Plan Step, decision B, the two rules of §5.
The case behind the name, seen in a Problem Domain's work: CBC Run 3, a Backend Repo when Backend Repos were called CBC Runs, made a thing the Maintainer Repo had no word for. It was called a template, a specification, a convention and trial evidence before it got its own, on 2026-09-23 (the shapes manual, What it is for; ADR-0035).
The evidence for §5, seen in the same work: CBC Run 3's slice-record Output Shape, read only at the Plan Step Gate, was revised three times, each from a real miss. Its evidence-test Output Shape, loaded while every test was written from SL-3 on, was followed by SL-4's tests and taught nothing. Its reviewer moved every Output Shape to the Plan Step Gate (CBC Run 3's RETRO D12, D13 and D18; ADR-0052). CBC Run 6 read its Output Shapes at the Plan Step Gate only: one rework for each kind of output, at its first close, each a real miss (its CBC Run Reading of 2026-11-26, TAUGHT-2).
The evidence for §3's shared weakness: none of CBC Run 3's twenty kills had a worked example with numbers, so an Output Shape copied from them would never have asked for one (CBC Run 3's RETRO D29; ADR-0052).
What stands on it: its Problem Domain Idea in CBC backend design. It points here, and never retells it.
How it is edited:
- It gives no example from one Problem Domain's work.
- It names no file that carries its rules to the agent: that is each Adapted Case's.
- A trial, as in the layers of knowledge: a section's rules close it, in a last paragraph marked Rules, and govern that section.
-->

This document says what an Output Shape is: what a kind of output looks like, written down once and read against each new output of its kind after it is made. It names no Problem Domain: each Problem Domain Idea adapted from it says where its repos keep their Output Shapes, and how they travel.

Its neighbours: when an output opens, grows and closes is the idea that owns the output's; what a Plan Step Gate holds is records' (`knowledge/backbone-ideas/records.md` §4, *The plan*); which file carries a rule to the agent is agent files' (`knowledge/backbone-ideas/agent-files.md`).

## 1. Its Defined Terms

- **Output Shape:** what a kind of output looks like, its form and never its content, written from outputs that exist and read against a new output only after it is made, at the Plan Step Gate.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Backbone Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Instruction Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Plan Step | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |
| Plan Step Gate | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. What an Output Shape says

An Output Shape says what a kind of output looks like: which parts it has, in what order, what each is for, and what a part must contain. It never says what the content is. It can say a worked example needs real numbers. It cannot say which numbers, or whether the example is any good. That limit keeps a check against an Output Shape from turning into a review of the work.

It says what an output looks like while it exists. When the output opens, grows and closes is the idea that owns the output's. An Output Shape that restates it is a copy, and a copy drifts (`knowledge/backbone-ideas/one-home.md` §3, *A fact and its home*).

Without an Output Shape, each output works out its form again, or a template is filled in.

**Rules:**

- An Output Shape states form, never content.
- It never states when its output opens, grows or closes.

## 3. How an Output Shape is written

An Output Shape is written from outputs that exist, in one of two ways, neither above the other:

- **it recurred:** a pair is the evidence, and what they share is the Output Shape;
- **it was judged worth keeping:** one output was reworked until it read well, and someone decided that should hold beyond it.

One designed in advance, from an idea of how the work should go, is ruled out. Everything measured against it afterwards would measure the guess.

Before it is written, its examples are read side by side, for where they differ and for what they could all do better. A difference ends as one form for all, a variant the Output Shape names, or a better form none had. A weakness every example shares never shows by comparing them. It shows only when they are read against what went wrong. Then the Output Shape is tried on the examples it came from.

An Output Shape catches a part that is missing. It does not catch a part that kept its place and lost half its meaning: only reading the output shows that.

**Rules:**

- An Output Shape is written from outputs that exist, never in advance.
- Its examples are read side by side, and against what went wrong, before it is written.
- It is tried on the examples it came from.

## 4. What an Output Shape is not

Four things are easily taken for an Output Shape:

- **a template:** its content is gaps to fill in. An Output Shape is read against finished work. Filling one in is the failure it guards against: what does not fit is hidden in a completed form;
- **a specification:** a test can check that work conforms to one. Nothing can test that a passage reads well, so a difference from an Output Shape is a question, not a failure;
- **a rule:** leaving a rule owes an explanation. An Output Shape expects differences: a difference is how it gets corrected, and may end with the Output Shape changing, not the output;
- **trial evidence:** both are kept from the writer, for opposite reasons. Trial evidence is withheld so that it stays withheld: a writer who has seen it is measured for imitation, not independence, and showing it destroys the measurement. An Output Shape is withheld only until the Plan Step Gate, where being read against the work is its whole point.

**Rules:**

- An Output Shape is never filled in.
- A difference from it is a question, never a failure.

## 5. Read only after the work

An Output Shape is read at the Plan Step Gate, when the Plan Step closes. Nothing puts it in front of the writer while the work is done.

Work done without it in view can show that the Output Shape is wrong, or that a new one is needed. Work done to it can only conform. So the first output of a kind is read against the Output Shape, never written from it.

What must hold while the work is done is not an Output Shape. It belongs to the Instruction Text that runs the work. Where an Output Shape names a part only the work can produce, the Instruction Text asks for that part, in its own words. Otherwise the Plan Step Gate finds it missing when it is too late to produce. The Instruction Text never carries the output's form: carrying it would put the Output Shape in front of the writer.

**Rules:**

- An Output Shape is read at the Plan Step Gate, and nothing puts it in front of the writer before.
- What must hold while the work is done belongs to the Instruction Text that runs the work.
- An Instruction Text asks for a part only the work can produce, in its own words.
- An Instruction Text never carries the form of an output an Output Shape governs.

## 6. Its two layers

An Output Shape is written in two layers:

- **the skeleton:** what it encodes, general by construction. It says "a worked example with real numbers from this system", not which numbers;
- **the illustrations:** the examples that fill its gaps, the repo's own, marked apart.

A reader in another repo takes the skeleton and leaves the illustrations, and nothing has to be rewritten when it is handed on.

**Rules:**

- An Output Shape marks its illustrations apart from its skeleton.

## 7. A difference at the Plan Step Gate

An Output Shape opens with one line that names the output it governs: which parts, of which kind of output. At the Plan Step Gate, what the Plan Step made is read against every Output Shape that governs it. When none does, nothing is checked, and that is an answer, not a gap.

The comparison is by judgment, not by text: does the output have the parts the Output Shape names, in its order, reading as it says? A tick records what it was checked against, "none" included. A tick with no note is what would be wrong.

A difference is named, never corrected: the line from the output and the line from the Output Shape, side by side. The Plan Step Gate says where two things differ, and a human says what it means. It ends one of four ways, decided for each difference, never by a policy of preferring one side:

- **the output drifted:** it is brought to the Output Shape;
- **the Output Shape was wrong here:** it changes, and the output stands;
- **each had something:** both move;
- **the output is a different kind:** both stand, and a new Output Shape starts from it (§3).

Any change is shown before it is made. An output closed before a change is not reopened: each looks like what the Output Shape asked for when it was written, and the difference between them records when the Output Shape changed.

An Output Shape that never changes is either finished or unread.

**Rules:**

- An Output Shape names, in its first line, the output it governs.
- What a Plan Step made is read against every Output Shape that governs it, and the tick names what it was checked against, or that none governs.
- A difference is named with both lines, never corrected, and a human ends it, one of four ways.
- An output closed before a change is not reopened.

## 8. Open questions

None is answered by the text above. Each is answered when work reaches it: its answer goes into the text above, and the question leaves this list.

1. **A part the work does not always produce:** may an Output Shape mark a part optional? Its trigger: the first Plan Step Gate that meets such a part.
2. **A part considered and empty:** does it say "none, because…", so it reads differently from a part left out? Its trigger: the first Plan Step Gate that meets one.
3. **A part never asked for:** when the Instruction Text never asked for a part an Output Shape names, is it a fifth ending, its fix going to the Instruction Text and the output recording the gap? Its trigger: the first Plan Step Gate that finds a part missing because nothing asked for it.
