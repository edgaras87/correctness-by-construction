# Looking back

<!--
What it is: one of the Backend Kit's files, the Adapted Understanding Text of its Adapted Case for looking back. It says why its Instruction Text is as it is, where only this Adapted Case relies on the reason.
What it stands on: knowledge/problem-domain-ideas/cbc-backend-design/looking-back-in-cbc-backend-design.md, kept in the Maintainer Repo. The rules this Adapted Case shares with applying the lessons, and why each is so, are there.
What stands on it: its Instruction Text, the retrospective Agent Skill, delivery/container/.claude/skills/retrospective/SKILL.md, copied to a Backend Repo's .claude/skills/retrospective/. It moves beside this text the first time the Backend Kit's files leave the Maintainer Repo, as the commit-messages Agent Skill does (devlog 2026-11-27, evening, the commit-messages manual's Plan Step, decision C). The Adapted Understanding Text for applying the lessons points at §2 and §3.
Its first sources, input and not rules: the retrospective manual, docs/conventions/retrospective/README.md, deleted on 2026-11-28, its last state in git at d53123af: The seats, The CBC Run's seat, its last paragraph; Why it arrives this way.
The decision behind them: ADR-0054.
The evidence for §3, seen in its Problem Domain's work: CBC Runs 4, 5 and 6, Backend Repos when Backend Repos were called CBC Runs, ran both Agent Skills with no guide, and none of their readings names a cost from it (temp/reading-run-4-2026-11-26.md, temp/reading-run-5-2026-11-26.md, temp/reading-run-6-2026-11-26.md).
It never loads; it is read when its Instruction Text changes.
-->

This text says why looking back reaches this repo's agent as an Agent Skill, why the look back and applying its lessons are two Agent Skills, and why no guide comes beside them. Each Defined Term here is defined in the Backend Kit's Defined Terms.

## 1. Why an Agent Skill

The look back is needed at one moment: the project has finished building, before its release. A Plan Step opens then, and names the Agent Skill, so the agent reads it whole at the moment of need, through the Pulled Channel. A pointer placed at its moment fires; the same pointer in a list read earlier may not.

A section in the plan did not work. Its moment was the project's end, which a project that stops early never reaches. And a section can hold questions, but not a way of working.

## 2. Why two Agent Skills

The look back and applying its lessons are two Plan Steps, kept apart, each with its own moment: the project finishing its building, and `RETRO.md` closing. One Agent Skill would bring both at the first moment, and a look back that may fix what it finds starts fixing.

## 3. Why no guide

No guide for the human comes beside the two Agent Skills. It would repeat them, and the two would drift. It is reopened if a human works the look back without reading the Maintainer Repo.
