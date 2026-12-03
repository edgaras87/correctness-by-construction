# 0098. Change becomes Change knowledge

Date: 2026-12-03
Status: Proposed, opened under the Commit Plan for Change knowledge.

## Context

Change is a Backbone Idea, with a Problem Domain Idea for each Problem Domain: Change, in keeping knowledge, and Change, in CBC backend design (ADR-0088). Its subject is a change to knowledge: knowledge entering the layers, or moving in them (`knowledge/backbone-ideas/change-knowledge.md` §2, *What a change is*). Its bare name reads as the plain word, or as an order. Its sibling Backbone Idea, New knowledge, names its subject in full.

Its cases sit in subject folders named after the idea (ADR-0096; ADR-0097): the Backend Kit's `keeping-knowledge/change/`, with change-a-kit-copy and take-the-kit-update, and our `.claude/understanding/change/`, with four understanding texts.

cover-new-work is written from New knowledge alone. New knowledge has one case on each side, so by ADR-0096's rule cover-new-work sits in `ways-of-working/` on both. Its work, writing knowledge no text holds yet, is one of the two kinds of change Change's §2 names.

The first birth, of `prepaid-balance`, writes a birth Agent Skill from Change's two *A birth* sections. Renamed before it, the Agent Skill carries the new name from its first line.

## Options considered

- **Change Idea.** Rejected: every text under `knowledge/` is an idea, and none carries the word. "Change Idea, in keeping knowledge" reads as a Problem Domain Idea's Defined Term.
- **Change kept.** Rejected: the reviewer's reading, above.
- **cover-new-work kept in `ways-of-working/`,** as ADR-0096's rule gives it. Rejected: it writes knowledge no text holds yet, which Change knowledge counts as a change, and its reader looks for it beside the other change cases.
- **One folder named for both ideas,** such as `knowledge/` or `touch-knowledge/`. Rejected: `knowledge/` is already the repo's top folder; "touch knowledge" is a coined word; and every other subject folder is named after one idea.

## Decision

1. **The Backbone Idea Change, and its two Problem Domain Ideas, are named Change knowledge,** in sentence case like New knowledge: *Change knowledge*, *Change knowledge, in keeping knowledge*, *Change knowledge, in CBC backend design*. Their files are named the same way.
2. **Their subject folders are named after it, `change-knowledge/`,** on both sides, by ADR-0096's rule.
3. **cover-new-work sits in `change-knowledge/`,** on both sides: the Backend Kit's Adapted Case, and our understanding text. It is the one case kept by its subject rather than by the idea it is written from.

## Consequences

- Every pointer to the three ideas' paths, and every use of the name in Living Text, follows. Each line is read first: the plain verb, and Defined Terms built on the word, such as Copy Change, Change Record and Change Walk, stay.
- `ways-of-working/` loses cover-new-work on both sides. §3.5 of the layers of knowledge, in keeping knowledge, says why it sits in `change-knowledge/`.
- A Backend Repo's landing paths do not change. `kit-files.md` changes its source column only.
- History keeps the old name: the devlog, closed ADRs, `.claude/decisions.md`'s entries, the parts of `TODO-CONVERSATION-MEMORY.md`, and `temp/`.
- It supersedes in part ADR-0088, in the idea's name, and ADR-0096 and ADR-0097, in the folder's name and where cover-new-work sits.
