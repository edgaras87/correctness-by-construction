# Infrastructure Establishment

<!--
What it is: the Adapted Understanding Text of its Adapted Case for Infrastructure Establishment. It says why its Instruction Text is as it is, where only this Adapted Case relies on the reason, and holds two reasons the cbc-bootstrap and infra-serve Agent Skills rely on too.
What it stands on: knowledge/problem-domain-ideas/cbc-backend-design/cbc-design-in-cbc-backend-design.md §7, Ready for an Invariant Slice, kept in the Maintainer Repo. What must stand before an Invariant Slice, and why, is there and in the Backbone Idea it adapts.
What stands on it: .claude/skills/infra-establish/SKILL.md, its Instruction Text, an Agent Skill, with its three references and six Agent Skill Templates; and, for §2 and §3, .claude/understanding/cbc-system-design/cbc-bootstrap.md and .claude/understanding/cbc-system-design/infra-serve.md.
Its first sources, input and not rules: the Agent Skill as it stood in delivery/spring-postgres/, in git at 8c941a7b; ADR-0008, which put the files a repo copies and fills in templates/; ADR-0013, which gave the README's Prerequisites section to this Agent Skill's close.
It never loads; it is read when its Instruction Text changes.
-->

This text says why Infrastructure Establishment reaches this Backend Repo's agent as an Agent Skill, why it is one stack's, and why it carries files to copy. Each Defined Term here is defined in the Backend Kit's Defined Terms.

## 1. Why an Agent Skill

Infrastructure Establishment is one whole piece of work, with a clear moment: CBC Framing is done, and the system needs a place to run. The agent knows the moment by the request in front of it. An Agent Skill is read at that moment, whole, through the Pulled Channel.

Its three references are the full procedure and two PostgreSQL walkthroughs. As parts of the Agent Skill, they are read only while Infrastructure Establishment runs.

## 2. Why one stack

What must stand before an Invariant Slice is the same on every stack. How it is made to stand is not. This Agent Skill stands the Runtime Ground up by the Stack Default, podman containers driven by compose, and its references and templates are PostgreSQL's. The cbc-bootstrap Agent Skill builds on it with Spring Boot, and the infra-serve Agent Skill keeps it.

So the three are one stack's. A Backend Repo is born with them only when it builds on Spring and PostgreSQL. One on another stack is born without them.

## 3. Why files to copy

The Runtime Ground's files, such as `compose.yaml` and `bootstrap.sql`, are Agent Skill Templates. A Backend Repo copies each one, fills it, and keeps the filled file as its own. When the Backend Repo's decided stack differs from what a template implements, the decided stack wins: a template carries one stack's assumptions, and a decided constraint is the Backend Repo's own. The deviation is recorded as a decision.

Kept in the Agent Skill's folder, each has one master, and the folder holds every file its references point at. A reference is different: the agent reads it and imitates it, and copies nothing from it.

The README's Prerequisites section comes from one of these templates, at this Agent Skill's close. That is the moment the Runtime Ground stands, and the section's facts become true.
