# Output Shapes

<!--
What it is: one of the Backend Kit's files, the Adapted Understanding Text of its Adapted Case for Output Shapes. It says why its Instruction Text is as it is, where only this Adapted Case relies on the reason.
What it stands on: knowledge/problem-domain-ideas/cbc-backend-design/output-shapes-in-cbc-backend-design.md, kept in the Maintainer Repo. The rules this Adapted Case shares with every repo, and why each is so, are there and in the Backbone Idea it adapts.
What stands on it: its Instruction Text, the shapes-lifecycle Agent Rule, delivery/container/.claude/rules/shapes-lifecycle.md, copied to a Backend Repo's .claude/rules/shapes-lifecycle.md. It moves beside this text the first time the Backend Kit's files leave the Maintainer Repo, as the commit-messages Agent Skill does (devlog 2026-11-27, evening, the commit-messages manual's Plan Step, decision C). The Backend Kit's four Output Shapes, delivery/method/.claude/shapes/, copied to a Backend Repo's .claude/shapes/, name this text for why they are as they are (PLAN.md, the shapes manual's Plan Step, decision C).
Its first source, input and not rules: the shapes manual, docs/conventions/shapes/README.md, deleted on 2026-11-29, its last state in git at d53123af: What this is made usable as, its first item; Why it arrives this way.
It never loads; it is read when its Instruction Text changes.
-->

This text says why the rule for Output Shapes reaches a Backend Repo's agent as a Paths Rule, and why it says in place what it acts on. Each Defined Term here is defined in the Backend Kit's Defined Terms.

## 1. Why a Paths Rule

The rule's moment is an Output Shape being touched: read at a Plan Step Gate, changed when a difference ends, or written new. A Paths Rule on the Output Shapes' folder loads at that moment, and costs nothing in a session that touches none (`knowledge/backbone-ideas/how-an-agent-works.md` §3.3, *The Pushed Channel*).

The Output Shapes themselves reach no agent while the work is done, by design: nothing loads their folder (`knowledge/backbone-ideas/output-shapes.md` §5, *Read only after the work*). The rule loads only once an Output Shape is opened, so it never puts one in front of the writer.

## 2. Why it says what it acts on

A Backend Repo cannot open the Maintainer Repo's texts. So the rule says in place what an Output Shape is, how one is written, where it lives and how a difference ends: what the agent acts on when it touches one. The Backend Kit's four Output Shapes say none of it, and point at the rule.

## 3. Open

- **How a Kit Copy of an Output Shape changes:** the rule's §3 to §5 name the delivered-copies Agent Rule, today's way a Kit Copy is edited. They take the change-a-kit-copy Adapted Case's way the first time the Backend Kit's files leave the Maintainer Repo. Its trigger: that moment.
