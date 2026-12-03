---
paths:
  - ".claude/rules/**"
  - ".claude/skills/**"
  - ".claude/understanding/**"
  - ".claude/shapes/**"
  - ".claude/defined-terms.md"
---

# Change a Kit Copy

This rule governs every change to a Kit Copy. A file under these paths is a Kit Copy when `.claude/kit-version.md` lists it. This Backend Repo's own texts are not, and this rule does not govern them. Each Defined Term here is defined in the Backend Kit's Defined Terms.

## The rules

1. **Change a Kit Copy only when the work shows it does not fit what happened.** Never ahead, for what you foresee.
2. **Propose it; the human decides.** Make the Copy Change only on the human's word.
3. **Write its Change Record with it,** in a footer of the Kit Copy's Adapted Understanding Text. It is `.claude/understanding/<folder>/<name>.md`, in the folder of its subject, named after the Agent Skill or Agent Rule the Kit Copy belongs to; an Output Shape belongs to shapes-lifecycle. When only an Instruction Text changes, its Change Record goes there too. An Instruction Text with no Adapted Understanding Text carries its Change Record in its own footer.
4. **The Change Record holds:**
   - what changed, by meaning: the part, and what it says now. When some of the Adapted Case's texts were left as they were, whether they still match the Copy Change;
   - what happened, concretely, in this Backend Repo's own words, never written to sound general;
   - which work found it;
   - your proposal, marked as one: this Backend Repo's own problem, or one any repo would meet.
5. **Commit the Copy Change and its Change Record together.** Never commit a change to a Kit Copy without its Change Record. An Update Take is not a Copy Change, so its commits pass.
6. **Edit or reverse a Copy Change the same way.** Rewrite its Change Record to say the Copy Change as it stands; git keeps the old one.
7. **The gate of the Plan Step decides each Copy Change made in it:** kept, edited or reversed, its Change Record with it.
