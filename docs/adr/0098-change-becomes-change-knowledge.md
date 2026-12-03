# 0098. Change becomes Change knowledge

Date: 2026-12-03
Status: Accepted (2026-12-03, in the final records commit of the Commit Plan for Change knowledge; since it was proposed: decision 4, the idea-name rule, joined after the ideas were renamed); superseded in part by ADR-0099, decision 1, a Defined Term's words in lowercase counting as plain words.

## Context

Change is a Backbone Idea, with a Problem Domain Idea for each Problem Domain: Change, in keeping knowledge, and Change, in CBC backend design (ADR-0088). Its subject is a change to knowledge: knowledge entering the layers, or moving in them (`knowledge/backbone-ideas/change-knowledge.md` §2, *What a change is*). Its bare name reads as the plain word, or as an order. Its sibling Backbone Idea, New knowledge, names its subject in full.

Its cases sit in subject folders named after the idea (ADR-0096; ADR-0097): the Backend Kit's `keeping-knowledge/change/`, with change-a-kit-copy and take-the-kit-update, and our `.claude/understanding/change/`, with four understanding texts.

cover-new-work is written from New knowledge alone. New knowledge has one case on each side, so by ADR-0096's rule cover-new-work sits in `ways-of-working/` on both. Its work, writing knowledge no text holds yet, is one of the two kinds of change Change's §2 names.

An idea's title is in sentence case, and a Defined Term inside it keeps its capitals (writing rule 10). Three titles are a Defined Term's words: Commit sets, for Commit Set; Defined Terms; Output Shapes. So they look unlike the rest, and an idea whose own Defined Term later takes its words would be renamed again.

The first birth, of `prepaid-balance`, writes a birth Agent Skill from Change's two *A birth* sections. Renamed before it, the Agent Skill carries the new name from its first line.

## Options considered

- **Change Idea.** Rejected: every text under `knowledge/` is an idea, and none carries the word. "Change Idea, in keeping knowledge" reads as a Problem Domain Idea's Defined Term.
- **Change kept.** Rejected: the reviewer's reading, above.
- **cover-new-work kept in `ways-of-working/`,** as ADR-0096's rule gives it. Rejected: it writes knowledge no text holds yet, which Change knowledge counts as a change, and its reader looks for it beside the other change cases.
- **One folder named for both ideas,** such as `knowledge/` or `touch-knowledge/`. Rejected: `knowledge/` is already the repo's top folder; "touch knowledge" is a coined word; and every other subject folder is named after one idea.

- **Idea titles keeping a Defined Term's capitals,** as writing rule 10 gives them. Rejected: idea titles look unlike each other, and a Defined Term inside an idea that takes its words forces a rename.
- **Each idea's name a Defined Term,** defined in its own §1. Rejected: the definition retells the idea's own opening, and every use already carries a Fact Reference to its home.
- **Idea titles all lowercase, their Defined Terms kept.** Rejected: idea titles would follow one rule and section titles another, and a title such as *Output shapes* would hide that its subject is defined.
- **Defined Term and Output Shape dropped as Defined Terms.** Rejected: each is used across the repo and in every Backend Repo, and without its definition its meaning drifts.

## Decision

1. **The Backbone Idea Change, and its two Problem Domain Ideas, are named Change knowledge,** in sentence case like New knowledge: *Change knowledge*, *Change knowledge, in keeping knowledge*, *Change knowledge, in CBC backend design*. Their files are named the same way.
2. **Their subject folders are named after it, `change-knowledge/`,** on both sides, by ADR-0096's rule.
3. **cover-new-work sits in `change-knowledge/`,** on both sides: the Backend Kit's Adapted Case, and our understanding text. It is the one case kept by its subject rather than by the idea it is written from.
4. **An idea's name is plain words, never a Defined Term.** The Defined Terms an idea is about are defined in its §1, and borrowed where they are used. Decided after the rename's first commits, when the reviewer asked why Change knowledge is lowercase and Output Shapes is not.

## Consequences

- Every pointer to the three ideas' paths, and every use of the name in Living Text, follows. Each line is read first: the plain verb, and Defined Terms built on the word, such as Copy Change, Change Record and Change Walk, stay.
- `ways-of-working/` loses cover-new-work on both sides. §3.5 of the layers of knowledge, in keeping knowledge, says why it sits in `change-knowledge/`.
- A Backend Repo's landing paths do not change. `kit-files.md` changes its source column only.
- History keeps the old name: the devlog, closed ADRs, `.claude/decisions.md`'s entries, the parts of `TODO-CONVERSATION-MEMORY.md`, and `temp/`.
- Commit sets, Defined Terms and Output Shapes break decision 4. Their eight idea files are renamed in a second Commit Set, before the birth resumes.
- It supersedes in part ADR-0088, in the idea's name, and ADR-0096 and ADR-0097, in the folder's name and where cover-new-work sits.
