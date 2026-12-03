# Plain writing, in this repo

<!--
What it is: the Adapted Understanding Text of this repo's own Adapted Case for plain writing, at layer 4 (knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md §3.4, The layer of a repo's work). It says why its Instruction Text is as it is, where only this repo relies on the reason.
What it stands on: knowledge/problem-domain-ideas/keeping-knowledge/plain-writing-in-keeping-knowledge.md, the Problem Domain Idea it is written from. It adapts that text, and never retells it.
What stands on it: its Instruction Text, the writing Agent Rule, .claude/rules/writing.md.
Its place in the repo: .claude/understanding/ (ADR-0084). It never loads; it is read when its Instruction Text changes.
Its first sources, input and not rules: the writing manual, docs/conventions/writing/README.md, deleted on 2026-11-28, its last state in git at d8b465fe: What this is made usable as, this repo's Agent Rule and glossary; The seats, the Concept Deliverer's half; Why it arrives this way; §2, rule 9, its hyphen count, the four things written otherwise and the glossary (PLAN.md, the writing manual's Plan Step, decision A); and the writing Agent Rule's header comment, at 4c6938f8.
-->

This text says why this repo's writing Agent Rule loads in every session, why its rule 9 is as it is, and why it differs from the Backend Kit's. Why plain writing is needed at all is plain writing's (`knowledge/backbone-ideas/plain-writing.md` §2, *Why plain writing*).

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Agent Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Ambient Channel | `knowledge/backbone-ideas/how-an-agent-works.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Change Walk | `knowledge/problem-domain-ideas/keeping-knowledge/one-home-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Defined Term | `knowledge/backbone-ideas/defined-terms.md` §1, *Its Defined Terms* |
| Paths Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |

## 2. Why every session

The rules bind as a text is written. This repo writes a text at every task: an answer, a record, a commit, or a text a Backend Repo's agent reads (`knowledge/problem-domain-ideas/keeping-knowledge/plain-writing-in-keeping-knowledge.md` §2, *What the rules reach*). A rule needed at every task reaches the agent through the Ambient Channel (`knowledge/backbone-ideas/how-an-agent-works.md` §7, *Choosing a channel*). The others miss the moment:

- **A Paths Rule** loads when a file under its paths is touched, after a new file's first draft is written. Chat has no path (`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/tool-binding/claude-code-tool-binding/understanding.md` §6, *Paths Rules*).
- **An Agent Skill** loads when the agent notices its moment. The failure here is not noticing: the agent writes in the voice it last read.
- **The agent's memory, or `CLAUDE.local.md`,** holds a lesson the agent does not act on as it writes. The local file is also one person's, and reaches no Backend Repo.

So the rules reach the agent as an Agent Rule with no `paths:` line. It costs one page in every session, so it stays one page.

## 3. Rule 9 and Defined Terms

Rule 9 says how every text of this repo uses a Defined Term: exactly as its home defines it, found by a search for its bold mark. How a Defined Term is made, its mark included, is Defined Terms' (`.claude/understanding/ways-of-working/defined-terms.md` §2, *Where a Defined Term lives*). Rule 9 holds none of it, so the same rules are not written twice (ADR-0095). Two parts of rule 9 are this repo's own:

- **Three things written otherwise.** A numbered thing is written by its owner and number; a label inside its owner keeps its case; and a path is written as it is.
- **A text that only uses Defined Terms.** The defined-terms Agent Rule loads only under `knowledge/` and `.claude/understanding/`, and rule 9 loads in every session. So rule 9 tells a text outside them that it never defines or borrows a Defined Term. Why is Defined Terms' (`.claude/understanding/ways-of-working/defined-terms.md` §3, *Texts that only use them*).

## 4. What is ours alone

This repo's rule is written from the same rules as the Backend Kit's, not copied from it. It differs where this repo does:

- **Its reach.** It names the texts a Backend Repo's agent reads, since their voice comes back in every Backend Repo that reads them (`knowledge/problem-domain-ideas/keeping-knowledge/plain-writing-in-keeping-knowledge.md` §2, *What the rules reach*).
- **Its examples.** They are this repo's: its records, its Agent Skills, its numbers.
