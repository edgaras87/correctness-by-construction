# Changelog

The concept-version log: each released entry is one concept version.
It says what changed in the concept and why, with CBC Run provenance
when the change came from a CBC Run's records, and which Agent Skills were
reviewed or re-derived.
Format: [Keep a Changelog](https://keepachangelog.com/) · Versions are
concept versions — whole numbers, not SemVer (ADR-0003).

<!-- Write entries WHEN the change lands. No repo pins a concept
     version now: a Backend Repo pins a Kit Version, and this file goes
     once the first Kit Update is sent (records, in keeping knowledge,
     knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md
     §6, No changelog). A version bump = a change
     that could invalidate a derived Agent Skill; editorial fixes go
     in the next version (ADR-0003). Categories:
     Added · Changed · Removed · Fixed.
     Releasing = rename [Unreleased] to [vN] - date, open a fresh one.
     [Unreleased] is the net change since the last release: a later
     change that undoes or reshapes an entry in it edits that entry,
     never adds a second. An entry is the concept, or an Agent Skill
     derived from it or checked against it; a convention's change,
     or the delivery's, is none — a manual has no version
     (ADR-0039).
     Why the form is as it is: (records, knowledge/backbone-ideas/records.md
     §8, The changelog). -->

## [Unreleased]

### Added

- **The method**, derived from concept v1:
  - the frame-the-system Agent Skill: an idea worked into one Falsifiable
    Promise, a System Definition and an Invariant Slice Registry;
  - the build-the-next-slice Agent Skill: one invariant carried through specify, plan, build
    and document, until a test that creates its adversity shows it
    holds.

  Each with its workflow and a worked example, and the build-the-next-slice
  Agent Skill with System Readiness's checklist it hands on
  (ADR-0008). The frame-the-system Agent Skill hands on no Agent Skill
  Template: it lists what the Invariant Slice Registry must carry,
  and the Invariant Slice Entry Shape checks it after the work. Both
  Agent Skills are kept in the Backend Kit's layer 3 and carry no line naming their foundation:
  each stands on the concept's canonical text, CBC design and its
  backend case. Beside them in layer 3, the Output Shapes
  their Plan Step Gates read: the Invariant Slice Record Shape, the
  Evidence Test Shape, the Enemy Collision Kill Shape and the
  Invariant Slice Entry Shape, from CBC Run 3's records (ADR-0052).
  The shapes-lifecycle Agent Rule says how each lives, and a Kit Copy
  of one changes as any other Copy Change does.
- **The stack's Agent Skills:** the infra-establish, infra-serve and
  cbc-bootstrap Agent Skills, for a Spring and PostgreSQL Backend Repo,
  with the Agent Skill Templates a Backend Repo fills and then owns
  (ADR-0029). They are kept in the Backend Kit's layer 3 beside the
  method's, and carry no line naming their foundation: each stands on what must
  stand before an Invariant Slice, in CBC design's backend case. The
  Backend Kit's Defined Terms hold the stack's words (ADR-0093).

### Changed

- **The Structural Walls chapter, harvested from CBC Run 3
  (`never-oversold`) — the concept becomes v2.** The top of the
  Structural Wall ranking is the store's refusal: a constraint, or a
  right withheld from the identity that writes. A new paragraph says
  who each Structural Wall leaves unbound: whoever can remove it. So
  the described adversary says who besides the system may write what
  it stores. A single checked entry path is a Structural Wall only where that
  answer names it the only writer. A plan derived from v1 could hold
  such a path as a Structural Wall with no answer behind it
  (ADR-0048). The build-the-next-slice and frame-the-system Agent Skills state the
  ranking anew.
- Chapter 03's sentence on when technology enters, corrected from
  the CBC Runs: after CBC Framing, each choice answerable to the
  Invariant Slice Registry — not "with the first slice". Editorial.
- Chapter 01's layer tags in full words, the number before the
  name: LAYER-1-ENVIRONMENT, LAYER-2-SYSTEM, LAYER-3-AREAS,
  LAYER-4-PROBLEMS, LAYER-5-INTERACTION, where it said L1 to L5.
  From CBC Run 3's retrospective; the names are the chapter's own.
  The method and stack Agent Skills use them. Editorial.
- The five chapters in plain words, and in the concept's Names:
  Invariant Slice, CBC Framing, System Guarantee, Structural Wall,
  Falsifiable Promise, Enemy Census and the rest, each defined where
  it was. Long sentences split, lists made of chained parts, figures
  replaced: the two "movements" are its two parts, "How it rots" is
  How it fails, "the joint" is the two components together, the
  Structural Walls' ranks have one name each. No meaning moves;
  concept v1 stays v1. Editorial.
- Chapter 00 names what design-before-code culture leaves out, as it
  names it for the other four practices: it puts the flaw in a
  document, but does not say what the document must hold. The
  chapter called them "five phases of one derivation" with four gaps
  listed.

### Removed

- The chapters' provenance headers. Each line was history, kept in
  `[v1]` below, ADR-0003 and git. Or it was the one instruction a
  CBC Run's copy needs, what may be done to it, which the CBC Run's
  own rule gives (ADR-0022, ADR-0051).

## [v1] - 2026-08-28

### Added

- The concept statement, as five chapters under `concept/`: the
  inversion and the derivation order (00), the layered system L1–L5
  (01), guarantees and the wall hierarchy (02), framing (03), the
  slice (04). Imported from the archive
  (system-design-method/birth-materials/concept/ @ fe0075d) unchanged
  in substance; the archive copy is now a historical snapshot.
