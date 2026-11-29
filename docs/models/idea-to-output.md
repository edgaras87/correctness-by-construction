# Idea-to-Output Model

A structured description of the kinds of text this repo holds, and
how each links to the others.
Its job is to answer, for any text, *what kind is this, and what
does it stand on* — instead of each session re-deriving the picture.

It is shrinking, as today's texts are rewritten into the layers
(ADR-0082, decision 2). §3.2, §3.3, §4, §5 and §6 point at their new homes,
and so do Output Shape in §2 and *governs* in §3.1. What it still
holds waits for a home not yet written:

- §1 to §3.1, the home of 4 Glossary Names: Idea Model, Work
  Approach, Output Form and Chain Link. They stay until the texts
  that use them are rewritten.

The model goes when the last of them has landed.

This is an Idea Model: the top Canonical Description of its chain. It binds
what stands on it. When the two disagree, either side may be
the wrong one (§3.3, *Settling a disagreement*).

---

## 1. The chain

```
  Idea Model ──► Canonical Description ──► Work Approach ──► output
                 (a manual,                (an Agent Skill,     ▲
                  the concept)              an Agent Rule,      │ governs, at the
                                            an Output Form)     │ Plan Step Gate
                                                           Output Shape ◄── written from outputs
```

Read left to right, it is the idea-to-output chain: each kind is
written from the one before it. A chain may start below an Idea Model.

## 2. The kinds

| Kind | What it is | Here |
|---|---|---|
| Idea Model | an idea any repo can adapt; its rules vary by repo, like an interface | `docs/models/`: the Tiers Model, this one |
| Canonical Description | how one thing is understood today, written down | a convention's manual; the concept, `concept/` |
| Work Approach | how a piece of work is done | an Agent Skill, an Agent Rule, an Approach on Trial, an Output Form |
| output | what the work produces | a record's entries, a CBC Run's Invariant Slices and code |
| Output Shape | its home: Output Shapes (`knowledge/backbone-ideas/output-shapes.md` §1, *Its Defined Terms*) | a CBC Run's `.claude/shapes/` |

An **Output Form** is how one output is written, read while it is
written, such as a record's header comment.

An Output Shape is not a step after the Work Approach: it is written
from outputs (`knowledge/backbone-ideas/output-shapes.md` §3, *How an
Output Shape is written*).

## 3. The Chain Links

### 3.1 The four Chain Links

| Link | From, the lower text | To, the upper text |
|---|---|---|
| stands on | a file | what the whole of it was written from |
| points | a line | the home of a fact it relies on: the one place that fact is written |
| governs | an output | the Output Shape it is checked against (`knowledge/backbone-ideas/output-shapes.md` §7, *A difference at the Plan Step Gate*) |
| written from | an output or Work Approach | the kind written from it (`knowledge/backbone-ideas/change.md` §4, *The arrows*) |

A file stands on one thing; a line may point at a fact's home in
any document at its own level or above
(`knowledge/backbone-ideas/layers-of-knowledge.md` §3, *The layers*).

A placed Work Approach stands on a Canonical Description, never on an
Idea Model directly. An Approach on Trial stands on none yet
(`knowledge/backbone-ideas/change.md` §4, *The arrows*).

### 3.2 The direction of a link

Which way a link points is the layers document's
(`knowledge/backbone-ideas/layers-of-knowledge.md` §3, *The layers*).

### 3.3 Settling a disagreement

Settling a disagreement is one home's
(`knowledge/backbone-ideas/one-home.md` §8, *A disagreement*).

## 4. The two directions

How a text is written from the one above it, and how new knowledge
goes up, is Change's (`knowledge/backbone-ideas/change.md` §3, *How
the layers fill*, and §4, *The arrows*).

## 5. An Idea Model and a concept

The concept is now a Backbone Idea, CBC design
(`knowledge/backbone-ideas/cbc-design.md`), adapted in each Problem
Domain as any Backbone Idea is
(`knowledge/backbone-ideas/layers-of-knowledge.md` §3.2, *The Problem
Domain layer*). The Backend Repos' adaptation is CBC design, in CBC
backend design
(`knowledge/problem-domain-ideas/cbc-backend-design/cbc-design-in-cbc-backend-design.md`).
How a project changes its copy, and how this repo reads the
change, is Change, in CBC backend design
(`knowledge/problem-domain-ideas/cbc-backend-design/change-in-cbc-backend-design.md`
§2, *Changing a Kit Copy*). The rest of this section was judged not
needed (PLAN.md, the concept split's Plan Step, 2026-11-29): a concept
with one form, copied whole, and an Idea Model of what a concept is,
are answered by the layers.

## 6. A convention

How a rule in an Agent Skill or Agent Rule is written, and what it asserts, is agent files' (`knowledge/backbone-ideas/agent-files.md` §7, *Agent Skills and Agent Rules*). The rest of this section was judged not needed (PLAN.md, the conventions manual's Plan Step, 2026-11-29). The manual's level is one home's: an Instruction Text applies its Understanding Text, and does not explain it (`knowledge/backbone-ideas/one-home.md` §7, *What stands on a text*). A convention against the concept is §5's.
