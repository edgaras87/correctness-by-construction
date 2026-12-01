# Visual comparison

<!--
What it is: one of the Backend Kit's files, the Adapted Understanding Text of its Adapted Case for visual comparison. It says why its Instruction Text is as it is, where only this Adapted Case relies on the reason.
What it stands on: knowledge/problem-domain-ideas/cbc-backend-design/visual-comparison-in-cbc-backend-design.md, kept in the Maintainer Repo. The rules this Adapted Case shares with every repo, and why each is so, are there and in the Backbone Idea it adapts.
What stands on it: .claude/skills/visual-comparison/SKILL.md, its Instruction Text, an Agent Skill.
Its first source, input and not rules: the visual-comparison manual, docs/conventions/visual-comparison/README.md, deleted on 2026-11-27, its last state in git at e8edf8f3: Why it arrives this way.
The decisions behind it: ADR-0027, ADR-0028 and ADR-0030.
It never loads; it is read when its Instruction Text changes.
-->

This text says why visual comparison reaches this Backend Repo's agent as an Agent Skill. Each Defined Term here is defined in the Backend Kit's Defined Terms.

## 1. Why an Agent Skill

A comparison is needed at one moment: a structure is hard to see, and more than one way of showing it could work. The agent knows the moment by the question it faces. An Agent Skill is read at that moment, whole, through the Pulled Channel.

Nothing else would bring it up then. No file is touched that a Paths Rule could load on, and nothing in a record names the moment.
