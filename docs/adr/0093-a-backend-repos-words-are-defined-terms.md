# 0093. A Backend Repo's words are Defined Terms, in its own terms text

Date: 2026-12-02
Status: Accepted (2026-12-02, the reviewer, at the opening of the glossaries Plan Step; unchanged since). Supersedes 0076 in part: for the Backend Kit, a defined thing is written by its Defined Term, and no glossary lists it.

## Context

Three delivered glossaries, the container's, the method's and the stack's, listed the words the Backend Kit's files use. The map's QUESTION-2 had them fold into the Backend Kit's Defined Terms, in place (`temp/rewrite-map.md` §10, *Shared questions*). At the opening, by script, 117 of their 132 Names already had an entry in the Backend Kit's terms text. Of the other 15, 6 were used by a Kit Copy with no entry, 7 were old words on Kit Copy lines, and 2 were used nowhere.

A Backend Repo also kept a glossary of its own, from a Record Stub, for the words it coins, under the Backend Kit's writing rule 9. Where a Backend Repo defines a word it coins was open question 1 of Defined Terms, in CBC backend design. The rename item listed Glossary Name among the Backend Kit's old words, to be decided by the first Plan Step that meets it.

The Backbone Idea already says where a Defined Term is defined: in one text, at the highest layer it holds (`knowledge/backbone-ideas/defined-terms.md` §4, *Where it is defined*). A word a Backend Repo coins holds in that Backend Repo alone. It cannot go into the Backend Kit's terms text, a Kit Copy.

## Options considered

- **Keep the Backend Repo's glossary,** its Name question left to open question 1. Rejected: the layers already hold the idea, in both Problem Domains, and the glossary is the way of the texts the rewrite has not reached.
- **Remove the glossary, with no home for a Backend Repo's own words.** Rejected: the first Backend Repo coins words at CBC Framing, and would have nowhere to define them.
- **Each text that coins a word defines it,** in its own *Its Defined Terms*. Rejected: the CBC Framing Exports would take a section of their own, and a search would span many files.
- **Sweep every file this work touches for every old word.** Rejected: that is part of the rename pass, done early.

## Decision

1. **A Backend Repo's own words are Defined Terms,** under the same Backbone Idea. The glossary, the Name Glossary Name and the glossary's rule 9 leave the Backend Kit. Ours stay until the rewrite's last text (`temp/rewrite-map.md` §10, QUESTION-2).
2. **A Backend Repo defines them in one terms text of its own,** `docs/defined-terms.md`, born from a Record Stub in the form of the Backend Kit's terms text. The names of the Backend Kit's own work have its terms text for their home, and a Backend Repo's own names have its own. Defined Terms, in CBC backend design, says so, and its open question 1 leaves: whether such a word goes up is Change's open question 5, in keeping knowledge.
3. **Old words change only on the lines this work changes,** by the rename item's decided words. Every other line, and the 7 old words the delivered glossaries defined, stay with the rename pass, due before the first Backend Repo's birth.

## Consequences

- The three delivered glossaries and the glossary's Record Stub are gone, and `delivery/`'s three group folders with them. The Pure Seed copies the new Record Stub, and was run whole.
- The Backend Kit's terms text takes the 6 missing entries and loses Glossary Name's. Idea Model and Receipt Branch, used nowhere, get none.
- The Backend Kit's writing rule 9 writes a defined thing by its Defined Term, as the two terms texts define it. The Entry File, cbc-framing, apply-retrospective and the establishment walk point at the terms texts.
- Until the rename pass, Concept Repo, CBC Run Hand-off, Pure Seed and Work Approach stand on Kit Copy lines with no definition. Nothing ships before the rewrite closes.
- ADR-0076's status names this ADR.
