# The Problem Domain Ideas, reread

<!-- A draft: the findings of the open Plan Step "Reread the Problem
     Domain Ideas" (PLAN.md), listed under each Backbone Idea before
     its fixes. Each finding names its file, section, quote, the
     question it answers, the agent's recommendation and, once the
     reviewer decides, its ending. The four questions are the Plan
     Step's Notes'. Deleted at the Plan Step's close; git keeps every
     version. -->

## 1. Commit sets

Read whole: `knowledge/backbone-ideas/commit-sets.md`, beside
`knowledge/problem-domain-ideas/keeping-knowledge/commit-sets-in-keeping-knowledge.md`
and
`knowledge/problem-domain-ideas/cbc-backend-design/commit-sets-in-cbc-backend-design.md`.

Question 1 finds nothing: neither Problem Domain Idea reads as an
account, and each lived case sits only in its header's first sources.

**F1.** Keeping knowledge, §3, *A follower for the agent files*.
- Quote: "A Commit Plan plans an agent file's follower as a commit
  of its own, after the text it follows."
- Question 2: the split of agent files holds in every repo
  (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*),
  and the Backbone Idea already says it, split when met
  (`knowledge/backbone-ideas/commit-sets.md` §4, *How the commits are split*).
  What differs here is how often: the agent files are built on ideas
  this same repo keeps, so a follower is common, and worth planning.
  The text does not say so, and reads as a rule for every repo.
- Recommendation: it stands, with one sentence: elsewhere a follower
  is rare and split when met; here it is common, so it is planned.
- Ending: stands, with that sentence before its rule, on the
  reviewer's word. Raising the rule to the Backbone Idea was
  rejected: in a Backend Repo a follower is rare.

**F2.** Keeping knowledge, §4, *The sweep weighs most*.
- Quote: "Older text is often wrapped, so a search line by line
  misses a name broken across two lines. So the sweep before the
  close finds most here."
- Question 2: the wrapped line is the Backbone Idea's already
  (`knowledge/backbone-ideas/commit-sets.md` §6, *The close*).
- Question 4: "weighs most" and "finds most" rank the sweep above the
  close's other checks; the source is one missed quote.
- What differs here: many Fact References point at each text, so a
  moved home reaches many files; older text is wrapped and newer text
  is not, since writing rule 11 set no line width.
- Recommendation: keep those two, drop "most", and retitle the
  section, such as *The sweep's reach*. No text quotes the title;
  the layers document's row for the idea, §3.2.1, sums it up and
  changes with it.
- Ending: fixed as recommended, on the reviewer's word: retitled
  *The sweep's reach*; the two that differ kept, the fact of wrapped
  text stated with no pointer to the writing rules, its source in the
  header.

**F3.** CBC backend design, §2, *Coherent as software*.
- Quote: "A module and the architecture paragraph that maps it land
  in one commit."
- Question 4: its source, the Backend Kit's commit-plan Agent Skill
  §3, gives it as an example of the revert test, not a rule; as the
  section's one rule, it is narrower than the section's point.
- Recommendation: the module and its paragraph stay as the example
  in the prose; the rule says the point: a commit reverted alone
  leaves the software, and the text that describes it, coherent.
- Ending: fixed as recommended, on the reviewer's word.

Checked and standing: "Nothing else differs", the CBC backend design
idea's opening, is set by the commit-plan manual's Plan Step's
decision C, on the reviewer's word.
