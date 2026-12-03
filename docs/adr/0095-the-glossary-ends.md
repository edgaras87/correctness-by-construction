# 0095. The glossary ends, and records use Defined Terms

Date: 2026-12-03
Status: Accepted (2026-12-03, the reviewer, decisions 1 to 4 of the glossary's end Plan Step).

## Context

Since ADR-0085 this repo's texts stand in two sets. Under `knowledge/` and `.claude/understanding/`, and in the Agent Skills and Agent Rules built there, each text defines its Defined Terms in its own first section, and borrows the rest by a Borrow Table. Every other text follows writing rule 9, which lists each Glossary Name once in `docs/glossary.md`. The glossary was to go when the last text outside the layers model was rewritten (ADR-0085, decision 3).

That never comes. A text's set is where it sits, and the records, `TODO.md`, `PLAN.md`, `README.md`, `ARCHITECTURE.md` and `CLAUDE.md`, sit outside `knowledge/` for good.

At the opening of the glossary's end Plan Step the glossary held 44 Names, by script. 29 were Defined Terms already, by their bold mark; Glossary Name was one of them. The other 15 named parts of the old exchange with the CBC Runs, which are no longer born after 2026-11-29, or, Foundation Line, a line the "What stands on it" line replaced.

## Options considered

**How a record finds a defined thing:**
- **A Borrow Table in every record,** as a text under `knowledge/` keeps one. Rejected: `TODO.md` alone runs to 1442 lines, and a table that size goes stale.
- **The glossary kept as an index of every Defined Term.** Rejected: each Defined Term written twice, at its home and in its entry, and the trigger for its end never fires.

**The 15 Names with no Defined Term:**
- **Define Pure Seed and its kin under `knowledge/`.** Rejected: new knowledge for a procedure the birth of the first Backend Repo deletes.
- **Their 69 lines in `delivery/installs/pure-seed.md` and `.claude/approaches-on-trial/auto-run.md` in plain words now.** Rejected: the first goes at the birth, and the second is rewritten for Backend Repos when its TODO item fires; the work would be done twice.

**What writing rule 9 keeps:**
- **How a defined thing is used, and how one is made: its mark, its 4-word trigger, its hyphen count.** Rejected: once a record never defines, the making is done only under `knowledge/` and `.claude/understanding/`, where the defined-terms Agent Rule already holds the mark. The same rules would sit in two places, and the hyphen count, held for a Glossary Name alone, would settle an open question for Defined Terms (`.claude/understanding/defined-terms.md` §6, *Open questions*, question 1).

## Decision

1. **A record uses a Defined Term, and never defines or borrows one.** It writes the Defined Term exactly as its home defines it, and its reader finds the definition by a search for the bold mark (`knowledge/problem-domain-ideas/keeping-knowledge/defined-terms-in-keeping-knowledge.md` §5, *Finding a definition*). A thing a record needs that no text defines is defined at its home under `knowledge/` or `.claude/understanding/` first.
2. **The 15 Names with no Defined Term retire, and none is defined.** Their uses outside history take plain words. A first-sources line that quotes a deleted manual's title keeps it.
3. **Three places keep the retired Names as written:** `delivery/installs/pure-seed.md`, `.claude/approaches-on-trial/auto-run.md`, and the drafts in `temp/`. The first two each take one header line pointing at the glossary's last state in git.
4. **`docs/glossary.md` goes, and with it the Defined Term Glossary Name.** Writing rule 9 keeps only how a defined thing is used: every text of this repo writes it by its Defined Term, exactly as its home defines it, and a numbered thing, a label inside its owner and a path are written as before. How a Defined Term is made, its mark included, is the defined-terms Agent Rule's alone. The hyphen count goes with rule 9's Glossary Name. The two sets of ADR-0085 become one.

This supersedes in part:
- ADR-0076 decision 1, rule 9's form of a Glossary Name; decision 2, the glossary as the list of Names; and decision 4, a glossary entry in the commit that first uses a Name;
- ADR-0078 decision 9, the groups of our glossary, and decision 12, a Name built on a Name, as rule 9 held it;
- ADR-0079 decisions 1 to 3, rule 9's bold and its Foundation Line value;
- ADR-0085 decision 3, the glossary kept until the rewrite.

## Consequences

- Each Defined Term is written once, at its home. A record that once leaned on a glossary entry now leans on that home.
- The defined-terms Agent Rule says how a record uses a Defined Term, as an exception to Defined Terms, in keeping knowledge, §4, *Borrowing a Defined Term*. It stays a Paths Rule on `knowledge/**` and `.claude/understanding/**`, where definitions are written; writing rule 9 loads in every session and reaches the records.
- A collision is found by the bold-mark search alone, with no glossary to search.
- The old words of `pure-seed.md` and `auto-run.md` are read from the glossary in git until each file goes or is rewritten.
