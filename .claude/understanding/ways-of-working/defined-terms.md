# Defined Terms, in this repo

<!--
What it is: the Adapted Understanding Text of this repo's own Adapted Case for Defined Terms, at layer 4 (knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md §3.4, The layer of a repo's work). It says why its Instruction Text is as it is.
What it stands on: knowledge/problem-domain-ideas/keeping-knowledge/defined-terms-in-keeping-knowledge.md, the Problem Domain Idea it is written from. It adapts that text, and never retells it.
What stands on it: .claude/rules/defined-terms.md, its Instruction Text, a Paths Rule.
Its place in the repo: .claude/understanding/ (ADR-0084). It never loads; it is read when its Instruction Text changes.
-->

This text says how this repo keeps its Defined Terms: which texts define them, how every other text uses them, and how a new one is checked. The Paths Rule built on it is what the agent acts on.

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Adapted Understanding Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Agent Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Borrow Table | `knowledge/problem-domain-ideas/keeping-knowledge/defined-terms-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Defined Term | `knowledge/backbone-ideas/defined-terms.md` §1, *Its Defined Terms* |
| Instruction Text | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Paths Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. Where a Defined Term lives

Every text of this repo uses Defined Terms, and only the layers model's texts define them: every text under `knowledge/` or `.claude/understanding/`, and every Agent Skill or Agent Rule built on one there. Every other text only uses them: the records, such as `TODO.md`, `PLAN.md`, `README.md` and `ARCHITECTURE.md`, and the rest. Until ADR-0095 those texts named their defined things in a glossary of their own, to go when the last of them was rewritten into the layers model. A record sits outside `knowledge/` for good, so that end could not come.

**Rules:**

- A Defined Term is defined only in the layers model's texts.
- A text's place is where it sits, not what it is about.

## 3. Texts that only use them

The Problem Domain Idea has every text borrow each Defined Term it uses, by its Borrow Table (`knowledge/problem-domain-ideas/keeping-knowledge/defined-terms-in-keeping-knowledge.md` §4, *Borrowing a Defined Term*). A text outside the layers model's texts is the one exception here. Its Borrow Table would run long and go stale: `TODO.md` alone runs to 1442 lines. Its reader finds a definition as the agent does, by a search for the bold mark (`knowledge/problem-domain-ideas/keeping-knowledge/defined-terms-in-keeping-knowledge.md` §5, *Finding a definition*).

**Rules:**

- A text outside the layers model's texts uses a Defined Term exactly as its home defines it, and never defines or borrows one.
- A thing such a text needs that no text defines gets its Defined Term in the layers model's texts first.

## 4. The collision search

The Problem Domain Idea searches every text a new Defined Term may be read with (`knowledge/problem-domain-ideas/keeping-knowledge/defined-terms-in-keeping-knowledge.md` §5, *Finding a definition*). Here that is every text of this repo.

**Rules:**

- Before a Defined Term is defined, its bold mark is searched for under `knowledge/` and `.claude/understanding/`, and its words in every other text of this repo.
- A hit is a collision, and one of the two names changes.

## 5. Why a Paths Rule

The Instruction Text is a Paths Rule on the layers model's folders. Its moment is when the agent reads or writes a text there and meets a Defined Term. Without it, the agent opens a home whole to find one definition, or reads a Defined Term as English (ADR-0085, its consequences). A Paths Rule loads when a file under its paths is read (`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/tool-binding/claude-code-tool-binding/understanding.md` §6, *Paths Rules*):

- an Agent Rule loaded in every session would cost every session that never opens the set;
- an Agent Skill fires only when the agent notices its moment, and the failure here is not noticing: a Defined Term read as English.

A text outside the layers model's texts is reached by writing rule 9 instead, which loads in every session. It uses a Defined Term and defines none, so it needs nothing more (`.claude/rules/writing.md`, rule 9).

**Rules:**

- A text written in the set before the agent reads any file there is written without the Paths Rule. It is checked against it once the Paths Rule has loaded.

## 6. Open questions

A question joins this list when work meets one, and leaves it once its answer is in the text above.

1. **A hyphenated word:** does it count as one word, toward a Defined Term's two words and its 4? Answered when the first hyphenated Defined Term is defined.
