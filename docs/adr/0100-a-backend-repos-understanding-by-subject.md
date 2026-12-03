# 0100. A Backend Repo's understanding texts by subject

Date: 2026-12-03
Status: Accepted (2026-12-03, in the final records commit of the Commit Plan for grouped understanding; unchanged since it was proposed).

## Context

The Backend Kit delivers 18 Adapted Understanding Texts. Each lands flat, at `.claude/understanding/<name>.md` in a Backend Repo, as `knowledge/adapted-cases/cbc-backend-design/kit-files.md` lists them. A Backend Repo's own new one goes there too, by the Backend Kit's cover-new-work Agent Skill.

This repo's own understanding texts sit in subject folders since ADR-0097, and the Backend Kit's cases since ADR-0096. The first birth, of `prepaid-balance`, is due: a landing path changed after it reaches the Backend Repo only by a Kit Update.

## Options considered

- **The flat folder kept.** Rejected: a Backend Repo's texts would be laid out unlike ours and unlike the Backend Kit's.
- **The Backend Kit's whole tree mirrored,** such as `keeping-knowledge/change-knowledge/`. Rejected: a Backend Repo holds one set of keeping-knowledge texts, so that level holds one entry.

## Decision

1. **A Backend Repo's Adapted Understanding Texts sit in subject folders, one level, none at the top of `.claude/understanding/`.** Decided in the birth Plan Step, decision 5, on the reviewer's word.
2. **Each folder is the text's subject folder in the Backend Kit.** A group with no subject folders, the CBC design group, gives its own name: `cbc-system-design/`.
3. **A Backend Repo's own new understanding text goes in a folder the same way,** the folder of its subject.

## Consequences

- Five folders at the first birth: `cbc-system-design/` 5, `change-knowledge/` 3, `looking-back/` 2, `ways-of-working/` 7, `tool-binding/` 1.
- `kit-files.md`'s 18 landing paths change, and every pointer to one.
- change-a-kit-copy finds a Kit Copy's understanding text by its name inside its folder; cover-new-work writes a new one in a folder.
- §3.5 of the layers of knowledge, in keeping knowledge, holds the rule.
- A Backend Repo names its folders by the Backend Kit's tree, where this repo counts its own cases (ADR-0097): it receives the Backend Kit's cases whole.
