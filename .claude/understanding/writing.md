# Plain writing, in this repo

<!--
What it is: the Adapted Understanding Text of this repo's own Adapted Case for plain writing, at layer 4 (knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md §3.4, The layer of a repo's work). It says why its Instruction Text is as it is, where only this repo relies on the reason.
What it stands on: knowledge/problem-domain-ideas/keeping-knowledge/plain-writing-in-keeping-knowledge.md, the Problem Domain Idea it is written from. It adapts that text, and never retells it.
What stands on it: its Instruction Text, the writing Agent Rule, .claude/rules/writing.md; and the glossary its rule 9 points at, docs/glossary.md. Rule 9 and the glossary go when the last text outside the layers model is rewritten (temp/rewrite-map.md §10, Shared questions, QUESTION-2).
Its place in the repo: .claude/understanding/ (ADR-0084). It never loads; it is read when its Instruction Text changes.
Its first sources, input and not rules: the writing manual, docs/conventions/writing/README.md, deleted on 2026-11-28, its last state in git at d8b465fe: What this is made usable as, this repo's Agent Rule and glossary; The seats, the Concept Deliverer's half; Why it arrives this way; §2, rule 9, its hyphen count, the four things written otherwise and the glossary (PLAN.md, the writing manual's Plan Step, decision A); and the writing Agent Rule's header comment, at 4c6938f8.
-->

This text says why this repo's writing Agent Rule loads in every session, why its rule 9 is as it is, and why it differs from the Backend Kit's. Why plain writing is needed at all is plain writing's (`knowledge/backbone-ideas/plain-writing.md` §2, *Why plain writing*).

## 1. Its Defined Terms

- **Glossary Name:** the name of a thing a text outside the layers model's set defines: two or more words, owner or kind first, each capitalized, listed once in `docs/glossary.md`.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Agent Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Ambient Channel | `knowledge/backbone-ideas/how-an-agent-works.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Change Walk | `knowledge/problem-domain-ideas/keeping-knowledge/one-home-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Foundation Line | `docs/conventions/conventions/` §1.3, *The Foundation Line*, in git at `a72724c0` |
| Paths Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |

## 2. Why every session

The rules bind as a text is written. This repo writes a text at every task: an answer, a record, a commit, or a text a Backend Repo's agent reads (`knowledge/problem-domain-ideas/keeping-knowledge/plain-writing-in-keeping-knowledge.md` §2, *What the rules reach*). A rule needed at every task reaches the agent through the Ambient Channel (`knowledge/backbone-ideas/how-an-agent-works.md` §7, *Choosing a channel*). The others miss the moment:

- **A Paths Rule** loads when a file under its paths is touched, after a new file's first draft is written. Chat has no path (`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/claude-code-tool-binding/understanding.md` §6, *Paths Rules*).
- **An Agent Skill** loads when the agent notices its moment. The failure here is not noticing: the agent writes in the voice it last read.
- **The agent's memory, or `CLAUDE.local.md`,** holds a lesson the agent does not act on as it writes. The local file is also one person's, and reaches no Backend Repo.

So the rules reach the agent as an Agent Rule with no `paths:` line. It costs one page in every session, so it stays one page.

## 3. Rule 9 and the glossary

Rule 9 writes a Glossary Name in a fixed form: two or more words, owner or kind first, each capitalized. Why it is written so is Defined Terms' (`knowledge/backbone-ideas/defined-terms.md` §2, *Why it is marked*). It binds outside `knowledge/` and `.claude/understanding/`, and outside the Agent Skills and Agent Rules whose understanding sits there. Inside, the defined-terms Agent Rule governs, and the glossary lists none of those names (ADR-0085). Three parts of rule 9 are this repo's own:

- **The hyphen count.** A hyphenated word counts as one word, toward the two words a Glossary Name needs and toward the 4 past which a shorter one is looked for: "never-event" is one word. The 4 is a count, so a script can find a Glossary Name past it.
- **Four things written otherwise.** A numbered thing is written by its owner and number; a label inside its owner keeps its case; a path is written as it is; and a Foundation Line's value is written as the file carries it, since the Change Walk searches for it exactly (`docs/conventions/conventions/` §1.3, *The Foundation Line*, in git at `a72724c0`).
- **The glossary,** `docs/glossary.md`. A word coined and never defined is a word the reader cannot check. So each Glossary Name is listed there once, in plain words, pointing at the home that defines it; the glossary's header comment holds the form of an entry. A Glossary Name a rewritten text now defines stays listed, pointing at its new home, until no text outside the layers model uses it (QUESTION-2). The Backend Kit's glossary files are its own Adapted Case's.

## 4. What is ours alone

This repo's rule is written from the same rules as the Backend Kit's, not copied from it. It differs where this repo does:

- **Its reach.** It names the texts a Backend Repo's agent reads, since their voice comes back in every Backend Repo that reads them (`knowledge/problem-domain-ideas/keeping-knowledge/plain-writing-in-keeping-knowledge.md` §2, *What the rules reach*).
- **Its examples.** They are this repo's: its records, its Agent Skills, its numbers.
