# Invariant Slice

<!--
What it is: one of the Backend Kit's files, the Adapted Understanding Text of its Adapted Case for the Invariant Slice. It says why its Instruction Text is as it is, where only this Adapted Case relies on the reason.
What it stands on: knowledge/problem-domain-ideas/cbc-backend-design/cbc-design-in-cbc-backend-design.md §7, The Invariant Slice, kept in the Maintainer Repo. Why an Invariant Slice works as it does, its unit, its four phases and its proof, is there and in the Backbone Idea it adapts.
What stands on it: .claude/skills/cbc-slice/SKILL.md, its Instruction Text, an Agent Skill, with its three references.
Its first sources, input and not rules: the concept's chapter on the Invariant Slice, concept/04-cbc-slice.md.
It never loads; it is read when its Instruction Text changes.
-->

This text says why the Invariant Slice reaches this repo's agent as an Agent Skill, and why System Readiness comes inside it. Each Defined Term here is defined in the Backend Kit's Defined Terms.

## 1. Why an Agent Skill

Working an Invariant Slice is one whole piece of work, with a clear moment: the next Invariant Slice is chosen in the Invariant Slice Registry, and the agent is asked to work it. The agent knows the moment by the request in front of it. An Agent Skill is read at that moment, whole, through the Pulled Channel.

Its three references are the workflow, System Readiness and a worked example. As parts of the Agent Skill, they are read only while an Invariant Slice is worked, and load nothing into a session that works none.

## 2. Why System Readiness comes inside it

System Readiness is the checklist a system passes before any Invariant Slice opens. CBC Framing hands off to it, and the Agent Skills that stand the system up point at it.

It is a reference of this Agent Skill because this Agent Skill is the one that reads it: its Stage 0 checks it against the repo, at every Invariant Slice. The others only point at it.
