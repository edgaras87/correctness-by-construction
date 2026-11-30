# CBC Framing

<!--
What it is: one of the Backend Kit's files, the Adapted Understanding Text of its Adapted Case for CBC Framing. It says why its Instruction Text is as it is, where only this Adapted Case relies on the reason.
What it stands on: knowledge/problem-domain-ideas/cbc-backend-design/cbc-design-in-cbc-backend-design.md, kept in the Maintainer Repo. Why CBC Framing works as it does, its order, its steps and what it produces, is there and in the Backbone Idea it adapts.
What stands on it: .claude/skills/cbc-framing/SKILL.md, its Instruction Text, an Agent Skill, with its three references.
Its first sources, input and not rules: the concept's chapter on CBC Framing, concept/03-cbc-framing.md; ADR-0008, which gave the Invariant Slice Registry an Agent Skill Template; knowledge/backbone-ideas/output-shapes.md §5, Read only after the work, for §2.
It never loads; it is read when its Instruction Text changes.
-->

This text says why CBC Framing reaches this repo's agent as an Agent Skill, and why it hands the agent no form to fill for the Invariant Slice Registry. Each Defined Term here is defined in the Backend Kit's Defined Terms.

## 1. Why an Agent Skill

CBC Framing is one whole piece of work, with a clear moment: a standing idea is brought to be framed. The agent knows the moment by the request in front of it. An Agent Skill is read at that moment, whole, through the Pulled Channel.

Its three references are long: the full procedure, a worked example and a one-page orientation. As parts of the Agent Skill, they are read only while CBC Framing runs, and load nothing into a session that does no framing.

## 2. Why no form to fill

The Invariant Slice Registry once came with an Agent Skill Template: a copy of its layout with gaps, filled in by the agent. A filled form looks complete even where something does not fit, so what does not fit stays hidden.

The Invariant Slice Entry Shape describes the same entries, and is read only after the work, to check it. A form handed over before the work would put that Shape in front of the agent while it writes. So `SKILL.md` lists what the Invariant Slice Registry must carry, in its own words, and leaves the layout to the work.

The form was used, and two fixes made to it held: a field with nothing in it yet says "none". Both now stand in the Invariant Slice Entry Shape's skeleton.
