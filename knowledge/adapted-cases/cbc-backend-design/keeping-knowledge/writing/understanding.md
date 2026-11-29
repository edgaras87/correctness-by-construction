# Plain writing

<!--
What it is: one of the Backend Kit's files, the Adapted Understanding Text of its Adapted Case for plain writing. It says why its Instruction Text is as it is, where only this Adapted Case relies on the reason.
What it stands on: knowledge/problem-domain-ideas/cbc-backend-design/plain-writing-in-cbc-backend-design.md, kept in the Maintainer Repo. The rules this Adapted Case shares with every repo, and why each is so, are there and in the Backbone Idea it adapts.
What stands on it: its Instruction Text, the writing Agent Rule, delivery/container/.claude/rules/writing.md, copied to a Backend Repo's .claude/rules/writing.md; and the glossary files its rule 9 points at, the Record Stub delivery/container/docs/glossary.md and the three delivered glossaries, delivery/container/docs/glossary/container.md, delivery/method/docs/glossary/method.md and delivery/spring-postgres/docs/glossary/stack.md. They move beside this text the first time the Backend Kit's files leave the Maintainer Repo, as the commit-messages Agent Skill does (PLAN.md, the facts-in-sync manual's Plan Step). Rule 9 and the glossary files go when the Maintainer Repo's last text outside the layers model is rewritten, and the Backend Kit's Defined Terms take the delivered names (temp/rewrite-map.md §10, Shared questions, QUESTION-2).
Its first source, input and not rules: the writing manual, docs/conventions/writing/README.md, deleted on 2026-11-28, its last state in git at d8b465fe: Why it arrives this way; What this is made usable as, the shipped files; §2, rule 9, its hyphen count, the four things written otherwise and the glossary (PLAN.md, the writing manual's Plan Step, decision A).
It never loads; it is read when its Instruction Text changes.
-->

This text says why plain writing reaches this repo's agent as an Agent Rule loaded in every session, and why its rule 9 is as it is. Each Defined Term here is defined in the Backend Kit's Defined Terms.

## 1. Why every session

The rules bind as a text is written, and every answer and every record is a text written (plain writing, kept in the Maintainer Repo, §2, *Why plain writing*). Only the Ambient Channel is in front of the agent at all of them (how an agent works, kept in the Maintainer Repo, §7, *Choosing a channel*):

- **A Paths Rule** loads when a file under its paths is touched, after a new file's first draft is written. Chat has no path (the Claude Code Tool Binding's understanding, §6, *Paths Rules*).
- **An Agent Skill** loads when the agent notices its moment. The failure here is not noticing: the agent writes in the voice it last read.
- **A note in the agent's memory,** or in one person's own instructions file, holds a lesson the agent does not act on as it writes.

So the rules reach the agent as an Agent Rule with no `paths:` line, loaded at the start of every session. The cost is one page in every session, so the Agent Rule stays one page.

## 2. Rule 9 and the glossary

Rule 9 writes a word given a meaning of its own in a fixed form: two or more words, owner or kind first, each capitalized. Why it is written so is Defined Terms' (Defined Terms, kept in the Maintainer Repo, §2, *Why it is marked*). Three parts of rule 9 are this Adapted Case's own:

- **The hyphen count.** A hyphenated word counts as one word, toward the two words a name needs and toward the 4 past which a shorter name is looked for: "never-event" is one word. The 4 is a count, so a script can find a name past it.
- **Four things written otherwise.** A numbered thing is written by its owner and number; a label inside its owner keeps its case; a path is written as it is; and so is the value of a file's foundation line, such as `concept v1`. Each is exact already, and is found by searching for it as it is written.
- **The glossary.** A word coined and never defined is a word the reader cannot check. So each such name is listed once, with its plain meaning, pointing at the text that defines it. This repo lists its own names in `docs/glossary.md`, started from its Record Stub. The names the Backend Kit's files are written in arrive with each Backend Kit Update, under `docs/glossary/`, one file per group.
