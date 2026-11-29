# Plan: correctness-by-construction

<!-- One Plan Step at a time: the piece of work being done now, in the
     form below. How a Plan Step opens and closes is the Plan Step Form's.
     Findings go to TODO.md the moment they appear, and docs/adr/ lists the ADRs
     itself (ADR-0041, ADR-0057). -->

## Legend

`[ ]` planned  ·  `[~]` in progress  ·  `[x]` done (+date)  ·  `[!]` blocked (+what unblocks) or stopped (+the Plan Step that must come first)  ·  `[-]` skipped (+why)

**Plan Step Gate** = exit criteria: verifiable facts, not intentions. A Plan Step is done only when every Plan Step Gate item is true.

---

## The Plan Step Form

<!-- Copied into a Plan Step when it opens, and filled in. The CBC Run's
     form, delivery/fills/cbc-run-pure-playbook.md, adapted to this
     Convention Seat (ADR-0057).
     Why the form is as it is: (records, knowledge/backbone-ideas/records.md
     §4, The plan; and records, in keeping knowledge,
     knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md §3). -->

**A Plan Step is the one piece of work being done now:** a CBC Run Reading,
or a TODO item big enough for a branch. It needs no Commit Plan when
each of its stages is one commit or a few: the stages already list the
commits. A stage that takes many commits opens a Commit Plan, under the
commit-plan Agent Skill. A small item needs no Plan Step, nor does a delivery
alone. TODO never repeats the open Plan Step; a TODO item that
becomes a Plan Step leaves TODO.

```markdown
## Step: <title>  (<the Agent Skills, Agent Rules and Approaches on Trial it uses, if any>)    [~]

Goal: <one sentence: what is true when this Plan Step is done>
Now: <the Agent Skill Stage or Approach on Trial Stage this Plan Step is in, or a stage its Notes list; one line>
Gate:
<the opening items below, filled in>
<this Plan Step's own items, asked of the goal, then checked against
 its Known already>
<the closing items below, filled in>
Notes: <opened <date>; its stages, and what each uses; what the
 reviewer signs and when; the ADRs and devlog entries behind it;
 Noticed for other ideas: each fact found for another idea, with that idea>
```

**The Now line names the stage the Plan Step is in, and changes when the
Plan Step enters a new one, not at every commit.** A Plan Step whose Work Approach
is known lists its stages in its Notes: an Agent Skill's, an Approach on
Trial's, or those of earlier work.

Inside a Commit Plan, it and the branch's log show where the
work is.

**The Plan Step Gate is written when the Plan Step opens, before any of its
work.** A Plan Step Gate written at the close describes what happened. It
does not set a standard the work was held to.

**At the opening.**

- [ ] The Plan Step's branch `<branch>`, if it has one, is cut from main,
      and nothing of the Plan Step was done on main.
- [ ] This Plan Step Gate was written before the work started.
- [ ] The Plan Step's Work Approach is known: the Agent Skills and Agent Rules it uses;
      an Approach on Trial in `.claude/approaches-on-trial/` that
      covers the work; or the stages its Notes list from earlier
      work. If none, the Plan Step drafted one
      (`.claude/approaches-on-trial/approach-drafting.md`).

**The Plan Step's own items,** written first, from the goal alone. Ask of
the goal: "how would I check that's true?" Each answer is one item:
a fact, checkable by looking, what and not how. Together they equal
the goal. For the goal of the Plan Step Birth CBC Run 6, "CBC Run 6 is born from
this repo at one Delivery Pin on main", one item is "CBC Run 6's birth entry names
one Delivery Pin, ours, and nothing from another repo". What a stage uses sets the order of
work, and its stages are not copied into the Plan Step Gate. An item is ticked
when it comes true, whenever that is.

**Known already.** The gates of the Agent Skills and Agent Rules a Plan Step uses,
their *Gates* sections. Once the own items are written, each is
checked against them by meaning: one already met adds nothing, and
one missed joins as an item. The Plan Step's Notes take their stages. A
Plan Step that uses none has only its own items.

**At the close.**

- [ ] Every link and path in the records resolves.
- [ ] Every ADR a record cites exists.
- [ ] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill.
- [ ] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed.
- [ ] New and changed text meets `.claude/rules/writing.md`.
- [ ] Every commit on `<branch>` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*).
- [ ] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*).
- [ ] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*).
- [ ] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept.
- [ ] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*).
- [ ] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*).

**When every item is ticked and committed,** main takes the Plan Step's
branch, if it has one, by fast-forward on the reviewer's word. Then
one commit on main closes the Plan Step. It removes the Plan Step from
this file and adds the devlog entry. The entry names the Plan Step,
what diverged from the plan, and the commit that holds the ticked
Plan Step Gate. Nothing is recorded before the
fast-forward that it would make untrue.

**A Plan Step can stop when another must come first.** It stays in
the plan, marked `[!]`: "stopped: <the Plan Step that comes first>",
naming the devlog entry that says why. Its Now line
keeps the stage it stopped at. Main takes its branch so far by
fast-forward, on the reviewer's word, and the next Plan Step is cut
from main. To resume, its branch is fast-forwarded to main, and it
restarts at that stage. Any stage whose input the other Plan Step
changed runs again. A ticked item stays ticked unless the other
Plan Step made it untrue.

**A Plan Step whose goal grew past one piece of work is re-cut.** Its
own items are struck, each naming the TODO item it moved to; its
stages become TODO items; and it closes as above, its devlog entry
saying why.

**A trial names the close that judges it.** A change to how work is
done, put on trial, names the Plan Step whose close judges it. Its
verdict there is one line: kept, changed or dropped.

**An item given here that does not fit a Plan Step** is struck there, with its
reason. That is a finding about the item, not a Plan Step skipping
work.

---

## Step: Split the concept into CBC design and its backend case  (the commit-messages Agent Skill; the idea-reread Approach on Trial)    [~]

Goal: every part of the concept, `concept/`, and of the Idea-to-Output
Model's §5 is held by CBC design, at layer 1, or by CBC design, in CBC
backend design, at layer 2, or was judged not needed; `concept/` stays
shipped, its text unchanged, as their follower.
Now: stage 6, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `concept-split-2026-11-29`, if it has one, is
      cut from main, and nothing of the Plan Step was done on main
      (2026-11-29, cut at `9c5fa549`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-11-29, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the map, `temp/rewrite-map.md` §9, *Every text*, and
      from the conventions manual's Plan Step; the idea-reread Approach
      on Trial at the close.

**The Plan Step's own items.**

- [x] `knowledge/backbone-ideas/cbc-design.md`, CBC design, holds every
      part the part check labelled general, and gives no example from
      one Problem Domain's work. A word bound to software, such as
      "code" or "request", is reworded; every other sentence keeps the
      concept's words (decision B)
      (2026-11-29, `c8d78684`).
- [x] `knowledge/problem-domain-ideas/cbc-backend-design/cbc-design-in-cbc-backend-design.md`
      holds every part the part check labelled backend: the concept's
      examples, each beside the claim it shows; the six ranks of the
      Structural Walls; a store refusing by withholding a right; one
      request followed through its whole life; no language, store or
      framework before CBC Framing ends; the proof as a test in code.
      It points at CBC design, and never retells it
      (2026-11-29, `8c36df30`).
- [x] Each section of the five chapters ends as the part check labelled
      it, and the commit that writes it names where. A part found in
      neither text is named, with the reviewer's word that it is not
      needed. A last read, chapter by chapter, finds nothing lost
      (2026-11-29: of 298 sentences, 245 stand word for word in the two
      texts, 47 in a changed form, and 6 only directed the reader
      between chapters, judged not needed (decision E); the three code
      blocks stand whole).
- [x] The concept's 24 Names are Defined Terms, each defined once, at
      the highest layer it holds, by the defined-terms Agent Rule; each
      bold mark is searched for a collision before it is defined. The
      shipped method glossary, `delivery/method/docs/glossary/method.md`,
      keeps pointing at `docs/concept/` (decision A)
      (2026-11-29, `c8d78684`: all in CBC design §1; the search found
      each only in the method glossary).
- [x] Each of the five chapters carries one header line naming the two
      texts it follows. No other line of `concept/` changes (decision A)
      (2026-11-29, `edc509ab`).
- [x] The Idea-to-Output Model's §5 points at its new homes, and its
      header no longer lists §5 as waiting. The model stays, for §1 to
      §3.1 (2026-11-29, `edc509ab`).
- [x] The layers of knowledge, in keeping knowledge, names the two
      texts as homes in §3.1's and §3.2.2's tables; its §3's item 5
      and §5's question 2 say the description's form, and whether a
      Backend Repo may change it, waits for the delivery's Plan Step
      (2026-11-29: the tables in `c8d78684` and `8c36df30`, item 5 and
      question 2 in `edc509ab`).
- [x] `ARCHITECTURE.md` §1.1, *The concept*, says the concept's
      canonical text is now the two texts, and `concept/` their
      shipped follower (2026-11-29, `edc509ab`).
- [x] TODO's "Split the concept into general understanding, the Backend
      Kit's backend case and their instructions, losing nothing" is
      reworded for what is left: the Method Group's labels and split,
      and the description's form. "Try CBC design on the finished
      Common Ground Problem" is checked against its trigger, the
      concept's split done. The map's five rows for `concept/` say
      where each chapter's parts went (2026-11-29, `032dce5a`: the
      trial now waits for the way chosen).
- [x] Every Living Text that names `concept/` as the concept's one home
      names the two texts, or is a shipped file that keeps
      `docs/concept/` (decision A). The Foundation Check Agent Rule's
      step 1 is read against this: it lists `concept/` as a Canonical
      Description (2026-11-29, `edc509ab`; the step stands unchanged,
      on the reviewer's word: a Change Walk on `concept/` still finds
      the Agent Skills on it).

**Known already.** The commit-messages Agent Skill has no *Gates*
section. The idea-reread Approach on Trial has no *Gates* section; its
stages run at the close, on CBC design and its one Problem Domain
Idea, the four questions asked of both.

**At the close.**

- [x] Every link and path in the records resolves (2026-11-29: by
      script, every path in the added lines, but the Backend Repo paths
      `docs/concept/` and `docs/system/`, and all 51 Fact References).
- [x] Every ADR a record cites exists (2026-11-29: no new one cited).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-11-29: identical, by `diff`).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed (2026-11-29: each hit is
      true, such as `concept/` shipped "today").
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-11-29: one title past 30 characters renamed, the backend
      case's §5.2; CBC design keeps the concept's sentences, dashes
      and semicolons included, by decision B).
- [x] Every commit on `concept-split-2026-11-29` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-11-29: 13 subjects to this commit, the longest 61).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-11-29, by script).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-11-29: none was noticed).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept (2026-11-29, `fd41c0b4`:
      one Idea of TODO's rewrite item).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-11-29: every line stands).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*):
      the idea-reread Approach on Trial, with its findings counted by
      script (2026-11-29, `5a94ca44`: 6 findings, 1 in CBC design and
      5 in its backend case, all fixed; its next evaluation stays at
      its tenth use, by TODO's item).

Notes: opened 2026-11-29. The concept: 5 chapters, 507 lines. A grep
for `concept/0`, `` `concept/` ``, "concept v1" and `docs/concept`,
outside the devlog, the ADRs, `temp/` and the concept itself, finds
87 lines in 32 files, 25 of them in the shipped method glossary. The five
Agent Skills that stand on it, 4,876 lines, are not this Plan Step's:
they move with the delivery's.
The split item's trigger, the way to keep what we know true chosen, is
lifted on the reviewer's word: ADR-0082's decision 2 counts as the way.
The part check, run before this opening, labelled each section:
- general, to CBC design: chapter 00 whole in its claims; chapter 01's
  five layers and two readings; chapter 02's five objects, one owner
  and one Structural Wall each, the walls ranked by who they bind,
  carefulness no wall, prevented and not detected; chapter 03's paper
  first, six steps, why this order and three exports; chapter 04's
  unit, four phases, proof standard, and the slices and the whole;
- backend, to CBC design, in CBC backend design: every example, such as
  money counted twice, a retried order, "use database constraints", a
  monolith or services, hammering an endpoint; the six ranks; refusal
  by withholding a right; one request's whole life; no language, store
  or framework before CBC Framing ends; the proof as a test in code;
- the Idea-to-Output Model's §5: a concept with one form, copied whole,
  is now an idea adapted in each Problem Domain (the layers of
  knowledge §3.2); a project's edit of its copy is Change, in CBC
  backend design; the Idea Model above the concept is CBC design
  itself. To be ended at stage 4.
Decisions, each on the reviewer's word:
- A: `concept/` stays shipped, its text unchanged, as the Backend Kit's
  description of CBC system design for a Backend Repo's readers, and
  follows the two texts. Its form, and whether a Backend Repo may
  change it, waits for the delivery's Plan Step, which moves the Agent
  Skills that stand on it.
- B: CBC design follows the other 13 Backbone Ideas: no example from
  one Problem Domain's work. Every example lands in layer 2, beside the
  claim it shows. TODO's "Decide whether the concept, the conventions
  and the Approaches on Trial keep examples" is not due: its trigger is
  the cbc-framing Agent Skill's rewrite.
- C, at stage 1: refusal by withholding a right is general in its
  principle, so CBC design §5.4 says it; the store and the identity
  stay in layer 2, as labelled.
- D, at stage 1: the two texts have no Rules paragraphs, since the
  concept states its rules in its sentences; the named practices of
  CBC design §3 and §8 stay at layer 1, as where the idea comes from.
- E, at stages 1 and 3: the sentences that only direct the reader
  between chapters go: chapter 00's "The main document. Read this
  first", and its "Described fully in its own chapter" and "each with
  its own chapter".
Not decisions: the method glossary follows A; the stack's question,
whether infra is only more input to the backend case, and the layers
document's §5 question 5, on the cbc-framing Agent Skill, wait with the
Agent Skills.
Stages:
1. CBC design, with its Defined Terms;
2. CBC design, in CBC backend design;
3. the last read, chapter by chapter, for anything lost;
4. the followers: `concept/`'s header lines, the Idea-to-Output Model's
   §5, the layers of knowledge, in keeping knowledge, `ARCHITECTURE.md`,
   TODO and the map; the agent files in a follower commit;
5. the idea reread, on CBC design and its Problem Domain Idea;
6. the close.
Noticed for other ideas: none yet.
