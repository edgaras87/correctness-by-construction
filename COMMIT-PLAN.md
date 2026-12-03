# Commit Plan: idea titles in plain words

## Summary — the state after all commits

Every idea's title is plain words, in sentence case. A Defined Term's
words written in lowercase count as plain words. So:

- *Commit sets* stays as it is;
- *Defined Terms* becomes *Defined terms*, with *Defined terms, in
  keeping knowledge* and *Defined terms, in CBC backend design*;
- *Output Shapes* becomes *Output shapes*, with *Output shapes, in
  CBC backend design*.

No file is renamed: the paths are lowercase already. The two Defined
Terms, Defined Term and Output Shape, stay, each defined in its idea's
§1.
§3.5 of the layers of knowledge, in keeping knowledge, says the rule
in its new words. TODO's item on renaming the three ideas goes, done.
The birth of `prepaid-balance` can resume.

## Commits

**1. `docs: add commit plan for idea titles in plain words`**
This file, once agreed.

**2. `docs(adr): ADR-0099, a Defined Term's words in lowercase`**
Proposed. It supersedes in part ADR-0098's decision 4: an idea's name
is plain words, never a Defined Term in its capitals; the same words
in lowercase are plain English. The reviewer's of 2026-12-03, each
name in turn: *Commit sets* stays; *Defined terms*; *Output shapes*.
Rejected: new words for the three, such as Planned commits and Exact
words; *Defined Terms* kept as an exception. ADR-0098's status names
it.

**3. `docs: Defined terms and Output shapes take plain titles`**
Every project-side use of the two ideas' names, 16 by an unwrapped
grep, each read first:
- the 5 titles: the two Backbone Ideas and their three Problem Domain
  Ideas;
- §3.1's and §3.2's tables of ideas in the layers of knowledge, in
  keeping knowledge: 8;
- 3 in prose: a TODO item, and two Backend Kit texts that name
  *Defined terms, in CBC backend design*.

In the same commit, §3.5's *Rules* take the rule's new words, and
TODO's "Rename the three ideas whose name is a Defined Term's words"
goes, done. The Foundation Check runs on §3.5 and on the renamed
ideas: only their titles change.

**4. `docs: ADR-0099 accepted`**
The final records commit, after a sweep for "Defined Terms" and
"Output Shapes" as idea names finds none in Living Text.

**5. `docs: close commit plan for idea titles in plain words`**
Deletes this file; its body says what diverged.

## Decisions taken inside this Commit Plan

- **Where the words name the thing, they stay.** "the Backend Kit's
  Defined Terms", a table row "Output Shapes" for the files in
  `.claude/shapes/`, and every other use of the Defined Terms.
- **Adapted Case titles stay.** The defined-terms Agent Rule's
  *Defined Terms*, our understanding text's *Defined Terms, in this
  repo*, and the shapes-lifecycle Adapted Case's *Output Shapes* are
  not ideas: §3.5's naming rule is for idea files. Their subject is
  the defined thing, so rule 10 keeps its capitals. So no agent file
  changes, and the Commit Set has no agent commit.
- **The TODO item goes in commit 3,** the commit that does its work.
- **On its own branch, `idea-titles-2026-12-03`, cut from main.**
  Main takes it by fast-forward on the reviewer's word. Then
  `birth-2026-12-03` is fast-forwarded to main, and the birth
  resumes at stage 1, decision 2.
