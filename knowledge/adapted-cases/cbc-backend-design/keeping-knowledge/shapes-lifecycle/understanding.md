# Output Shapes

<!--
What it is: one of the Backend Kit's files, the Adapted Understanding Text of its Adapted Case for Output Shapes. It says why its Instruction Text is as it is, where only this Adapted Case relies on the reason.
What it stands on: knowledge/problem-domain-ideas/cbc-backend-design/output-shapes-in-cbc-backend-design.md, kept in the Maintainer Repo. The rules this Adapted Case shares with every repo, and why each is so, are there and in the Backbone Idea it adapts.
What stands on it: .claude/rules/shapes-lifecycle.md, its Instruction Text, a Paths Rule. The Backend Kit's four Output Shapes, in .claude/shapes/, name this text for why they are as they are (PLAN.md, the shapes manual's Plan Step, decision C).
Its first sources, input and not rules: the shapes manual, docs/conventions/shapes/README.md, deleted on 2026-11-29, its last state in git at d53123af: What this is made usable as, its first item; Why it arrives this way. The Agent Rule as it stood in delivery/container/, in git at bf20032e; ADR-0035, which took it from CBC Run 3's lived work; ADR-0037, which keeps an Output Shape's definition in the rule, since a Backend Repo cannot open the Maintainer Repo's texts, and has an Output Shape state its form, never its lifecycle; ADR-0052, which set the one folder read at the Plan Step Gate, the look before an Output Shape is written, the four endings, and an Output Shape that names work asked for by its Agent Skill.
It never loads; it is read when its Instruction Text changes.
-->

This text says why the rule for Output Shapes reaches a Backend Repo's agent as a Paths Rule, and why it says in place what it acts on. Each Defined Term here is defined in the Backend Kit's Defined Terms.

## 1. Why a Paths Rule

The rule's moment is an Output Shape being touched: read at a Plan Step Gate, changed when a difference ends, or written new. A Paths Rule on the Output Shapes' folder loads at that moment, and costs nothing in a session that touches none (`knowledge/backbone-ideas/how-an-agent-works.md` §3.3, *The Pushed Channel*).

The Output Shapes themselves reach no agent while the work is done, by design: nothing loads their folder (`knowledge/backbone-ideas/output-shapes.md` §5, *Read only after the work*). The rule loads only once an Output Shape is opened, so it never puts one in front of the writer.

## 2. Why it says what it acts on

A Backend Repo cannot open the Maintainer Repo's texts. So the rule says in place what an Output Shape is, how one is written, where it lives and how a difference ends: what the agent acts on when it touches one. The Backend Kit's four Output Shapes say none of it, and point at the rule.
