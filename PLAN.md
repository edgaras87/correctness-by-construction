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
      and nothing of the Plan Step was done on main except a CBC Run Reading's
      read, which comes before the branch
      (`.claude/rules/working-a-reading.md`, step 1).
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

## Step: Rewrite the writing manual into the layers  (the commit-messages Agent Skill; the idea-reread Approach on Trial)    [~]

Goal: every part of the writing manual, `docs/conventions/writing/`,
stands at its layer, and the manual is gone; plain writing is a
Backbone Idea, with a Problem Domain Idea in each Problem Domain and an Adapted
Case on each side.
Now: stage 7, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `writing-2026-11-28`, if it has one, is cut
      from main, and nothing of the Plan Step was done on main
      (`.claude/rules/working-a-reading.md`, step 1)
      (2026-11-28, cut at `f3395392`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-11-28, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the map, `temp/rewrite-map.md` §9, *Every text*, and
      §10, *Shared questions*, and from the retrospective manual's
      Plan Step; at the close, the idea-reread Approach on Trial,
      `.claude/approaches-on-trial/idea-reread.md`.

**The Plan Step's own items.**

- [x] Plain writing is a Backbone Idea, `knowledge/backbone-ideas/plain-writing.md`,
      with its row in §3.1's table of the layers document in keeping
      knowledge. It holds the need and why each rule is so, but rule
      9 (decision A); rule 10 reaches every heading, but a form's
      fixed headings, a Stage heading and a numbered rule's bold lead
      (decision B). CBC Run 3's case is named in its header's first
      sources
      (2026-11-28, `f6d34daa`; its name, decision E, `f7dc7cf9`).
- [x] Plain writing has a Problem Domain Idea in each Problem Domain,
      `knowledge/problem-domain-ideas/keeping-knowledge/plain-writing-in-keeping-knowledge.md`
      and
      `knowledge/problem-domain-ideas/cbc-backend-design/plain-writing-in-cbc-backend-design.md`,
      each with its row in §3.2's tables. Each holds what holds for
      writing in its Problem Domain, a lived case only as the reason
      for a line, in its header's first sources
      (2026-11-28, `a1b5fc29`; trimmed by the reread, `1bd711cb`).
- [x] The Backend Kit's writing Agent Rule,
      `delivery/container/.claude/rules/writing.md`, is the Instruction
      Text of an Adapted Case at layer 3, with its Adapted
      Understanding Text at
      `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/writing/understanding.md`.
      It stays where it is until the exchange is rewritten, and carries
      no Foundation Line. Its understanding says why it loads in every
      session, and holds rule 9's three parts: the hyphen count, the
      four things written otherwise, the glossary (decision A). Its
      rule 10 titles every heading (decision B)
      (2026-11-28, `4c6938f8`).
- [x] Our writing Agent Rule, `.claude/rules/writing.md`, is the
      Instruction Text of our Adapted Case at layer 4, with its
      Adapted Understanding Text at `.claude/understanding/writing.md`.
      It carries no Foundation Line and comes under the defined-terms
      Agent Rule: a Borrow Table, its twins replaced. Its understanding
      holds rule 9's three parts (decision A); its rule 10 titles
      every heading (decision B)
      (2026-11-28, `1d08632e`; Glossary Name defined in its understanding's §1, `144ed0a0`).
- [x] The Defined Terms Problem Domain Idea holds none of this repo's
      own lines: its §4's Glossary Name sentence and its §6's open
      question 1, the hyphen count, stand in
      `.claude/understanding/defined-terms.md`, the question pointing at
      our writing understanding's §3; TODO's "Move this repo's own
      lines out of the Defined Terms Problem Domain Idea" has left
      (decision F)
      (2026-11-28, `aab01373` and `d8b465fe`).
- [x] The five glossary files carry no Foundation Line: `docs/glossary.md`
      names our understanding for writing as what it stands on; the
      Backend Kit's Record Stub `delivery/container/docs/glossary.md`
      and its three delivered glossaries name its Adapted Understanding
      Text for writing. The foundation-check Agent Rule's step 1 no
      longer lists the delivered glossaries among the files with a
      Foundation Line (decision D)
      (2026-11-28, `4c6938f8`, `1d08632e` and `9e7cca98`; with them, the conventions manual's §1.3 and the Foundation Check's records bullet, `5ce2a33e` and `8f424479`).
- [x] TODO's "Land the writing rules found in the problem draft" names
      the three rules held in Defined Terms, holds the two left, and
      its trigger is the rewrite's end (decision C)
      (2026-11-28, `a5d70382`).
- [x] Each part the map's §9 lists for the manual has landed, or was
      judged not needed, and the commit that ends it names where
      (2026-11-28, each named in `24dddc5d`'s body).
- [x] The manual is gone, and every Living Text that named its path,
      sections or name names where each part now stands
      (`knowledge/backbone-ideas/one-home.md` §5, *When a home moves*)
      (2026-11-28, `24dddc5d` and `144ed0a0`; by script, only PLAN's goal names its path, and the headers that mark it deleted).
- [x] The idea-reread Approach on Trial ran on the two Problem Domain
      Ideas of plain writing, and each finding has its ending; the findings
      are counted by script
      (2026-11-28: 3 by script, R1 to R3, listed in `874197d3`, ended in `1bd711cb`).

**Known already.** The commit-messages Agent Skill has no *Gates*
section, nor the idea-reread Approach on Trial; the own items stand
alone.

**At the close.**

- [x] Every link and path in the records resolves
      (2026-11-28, by script over the records: each resolves, but the deleted manual in PLAN's goal and seven paths inside a CBC Run, on lines this Plan Step did not touch).
- [x] Every ADR a record cites exists
      (2026-11-28, by script over the records: each exists).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-11-28: the two worked examples identical by `diff`, untouched; no other pair changed).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed
      (2026-11-28, by script: only standing phrases and quotes).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-11-28: each changed sentence re-read; each new title 30 characters or fewer, by script, but the four whose form fixes them).
- [x] Every commit on `writing-2026-11-28` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-11-28, by script: 20 subjects with this one, longest 60, none past 70).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-11-28, by script: none).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-11-28: the one noticed is struck, its item dropped on 2026-11-26).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept
      (2026-11-28: held in TODO as an Idea of the rewrite item, the last file of a kind to lose its Foundation Line, `2182218c`; the idea reread's in its Uses).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-11-28: read; each line passes; this Plan Step changed no line of it).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*)
      (2026-11-28: the idea reread's note in `c2b223dc`; handed over by TODO's "Evaluate the idea-reread Approach on Trial", due now at its third use).

Notes:
- Opened 2026-11-28, the twelfth Plan Step of TODO's "Rewrite today's
  Maintainer Repo into the layers model, by the map", chosen by the
  reviewer: the manual is the smallest left, 227 lines, and the text
  it needs first, the facts-in-sync manual, is gone (the map's §9).
  The TODO item stays: it is the whole rewrite.
- The texts it rewrites, by the map's §9: the manual. Writing is at
  layer 1, since both Problem Domains work by it (the map's
  QUESTION-7). Rule 9 and the glossary stay until the last text
  outside the layers model is rewritten (QUESTION-2).
- Decision A, at the opening, on the reviewer's word: the reason for
  rule 9 is Defined Terms' subject, and most of it is held there; the
  writing Backbone Idea does not take it. The three parts held nowhere
  else, the hyphen count, the four things written otherwise and the
  glossary, go to the two Adapted Understanding Texts for writing,
  since they explain the Agent Rules' rule 9, which goes with the
  glossary. Defined Terms' open question 1 points at our Agent Rule's
  rule 9.
- Decision B, at the opening, on the reviewer's word: rule 10 reaches
  every heading, since a Fact Reference carries an unnumbered heading's
  title too; it binds new and changed headings, with no sweep. By
  script, 348 unnumbered headings in 153 Living Text files, at most
  75 against the rule. The map's §8 row on unnumbered headings ends
  here. Rejected: a sweep now, against the light work from
  2026-11-26; numbered sections only, which leaves the reason unused.
- Decision C, at the opening, on the reviewer's word: TODO's "Land the
  writing rules found in the problem draft" is not due, since the
  repo is not yet fixed. Three of its five rules are held in Defined
  Terms' §3 and §4; the item holds the two left, and its trigger
  becomes the rewrite's end. Rejected: landing the two now, still on
  trial in one draft (ADR-0089).
- Decision D, at the opening, on the reviewer's word: the five glossary
  files lose `foundation: the writing convention`; each header names
  the Adapted Understanding Text for writing on its side as what it
  stands on. Rejected: keeping the lines until the glossary goes,
  which would name a convention with no manual.
- Decision E, at stage 1, on the reviewer's word: the idea is named
  Plain writing. "Writing" names an activity, not the subject, and
  stands on 149 lines of Living Text, so a search for the idea finds
  noise; "plain writing" stood on 1. The two Agent Rules and their
  Adapted Understanding Texts keep the name writing, as the
  commit-plan Agent Skill does under Commit sets. Rejected: "Text
  writing", not English; "Plain text", taken by the file format and
  visual comparison; "Readability", a measure; "How a text reads", a
  clause.
- Decision F, at stage 5, on the reviewer's word: decision A's pointer
  from Defined Terms' open question 1 to our Agent Rule's rule 9
  would run down from layer 2 to layer 4. Stage 5 is the next change
  to that Problem Domain Idea, the trigger of TODO's "Move this repo's
  own lines out of the Defined Terms Problem Domain Idea", so the item
  is done here: its two lines move to our Defined Terms understanding,
  and the question points at our writing understanding's §3, both at
  layer 4. Rejected: decision A's pointer, and a second change to the
  same text when the item came due.
- Where each part goes, from the part check at the opening:
  - the opening statement: the Backbone Idea's first line;
  - *What it is for*: its need in the Backbone Idea's body; CBC Run
    3's case in the header's first sources;
  - *What this is made usable as*: each text's header, "What stands
    on it"; the glossaries: decisions A and D;
  - the CBC Run's seat: writing in CBC backend design, and the Backend
    Kit's Adapted Understanding Text;
  - this repo's seat: writing in keeping knowledge, where its texts
    are read by a Backend Repo's agent; our Adapted Understanding Text;
  - §1, what it governs, history, dense Work Approaches, plain as the
    default: the Backbone Idea;
  - §2, why each rule: the Backbone Idea, but rule 9 (decision A); a
    Problem Domain's own example to its Problem Domain Idea;
  - *Why it arrives this way*: the two Adapted Understanding Texts;
  - *What this does not cover*: the Backbone Idea's opening, naming
    its neighbours;
  - *Where to look*: goes.
- Its stages, after TODO's problem-draft item, changed in the commit
  that follows the opening (decision C):
  1. the Backbone Idea, with its row in the layers table (decision B);
  2. the two Problem Domain Ideas, with their rows;
  3. the Backend Kit's Adapted Case: its Adapted Understanding Text,
     the Agent Rule's header and rule 10, and its four glossary files
     (decisions A, B, D);
  4. our own Adapted Case: our Adapted Understanding Text, the Agent
     Rule under the defined-terms Agent Rule, rule 10, `docs/glossary.md`,
     the foundation-check Agent Rule's step 1 (decisions A, B, D);
  5. this repo's own lines leave the Defined Terms Problem Domain
     Idea (decision F);
  6. the manual goes: the rename grep over its path, sections and
     name;
  7. the close, the idea-reread Approach on Trial first.
- Noticed for other ideas:
  - ~~TODO's "Rename the manuals, Agent Skills and Agent Rules that share
    a name" lists writing, a manual and an Agent Rule; once the manual
    goes, that pair no longer shares a name.~~ Struck at the close: the
    item was dropped on 2026-11-26 (`491e673e`), since the rewrite makes
    a manual and its Agent Skill one Adapted Case; it was read from
    TODO's old text at `f83d146b`.
