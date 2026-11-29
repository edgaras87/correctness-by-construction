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

## Step: Rewrite the shapes manual into the layers  (the commit-messages Agent Skill; the idea-reread Approach on Trial)    [~]

Goal: every part of the shapes manual, `docs/conventions/shapes/`,
stands at its layer, and the manual is gone; Output Shapes is a
Backbone Idea, with a Problem Domain Idea in CBC backend design and
the Backend Kit's Adapted Case for the shapes-lifecycle Agent Rule.
Now: stage 7, the close: the idea reread.
Gate:

**At the opening.**

- [x] The Plan Step's branch `shapes-2026-11-29`, if it has one, is cut
      from main, and nothing of the Plan Step was done on main
      (`.claude/rules/working-a-reading.md`, step 1)
      (2026-11-29, cut at `bb95e25b`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-11-29, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the map, `temp/rewrite-map.md` §9, *Every text*, and
      §10, *Shared questions*, and from the writing manual's Plan
      Step; at the close, the idea-reread Approach on Trial,
      `.claude/approaches-on-trial/idea-reread.md`.

**The Plan Step's own items.**

- [x] The layers Backbone Idea says that an idea that can be said
      without a Problem Domain's details is a Backbone Idea, even when
      one Problem Domain alone adapts it, and its §3.2 no longer says
      such an idea has no backbone above it
      (`knowledge/backbone-ideas/layers-of-knowledge.md` §3.2, *The
      Problem Domain layer*) (decision E). The map's QUESTION-7 names
      the new test (2026-11-29, `e811fdd9`; its follower `7a2abc48`).
- [x] Output Shapes is a Backbone Idea, `knowledge/backbone-ideas/output-shapes.md`,
      with its row in §3.1's table of the layers document in keeping
      knowledge. It defines Output Shape. It holds what an Output
      Shape says, how one is born, its examples, what it is not, why
      it is read only after the work, a difference and its four
      endings, and its two layers. It holds the two rules on a Work
      Approach: it asks for what goes in, and carries no form of the
      output (decision B). The three untried cases are its open
      questions, each with its trigger (decision B). CBC Run 3's case
      is named in its header's first sources (2026-11-29, `cff4e269`).
- [x] Output Shapes has a Problem Domain Idea in CBC backend design,
      `knowledge/problem-domain-ideas/cbc-backend-design/output-shapes-in-cbc-backend-design.md`,
      with its row in §3.2.2's table. It holds what CBC backend design
      adds, a lived case only as the reason for a line, in its
      header's first sources (2026-11-29, `d7c2a503`).
- [x] Keeping knowledge has no Problem Domain Idea of Output Shapes,
      and this repo no Adapted Case of it (decision A) (2026-11-29,
      none written).
- [x] The Backend Kit's shapes-lifecycle Agent Rule,
      `delivery/container/.claude/rules/shapes-lifecycle.md`, is the
      Instruction Text of an Adapted Case at layer 3, with its Adapted
      Understanding Text at
      `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/shapes-lifecycle/understanding.md`.
      It stays where it is until the exchange is rewritten, and carries
      no Foundation Line (decision C) (2026-11-29, `35c1ac8e`).
- [x] The method's four Output Shapes,
      `delivery/method/.claude/shapes/`, carry no Foundation Line; each
      names the Backend Kit's Adapted Understanding Text for Output
      Shapes as what it stands on. The conventions manual's §1.3, *The
      Foundation Line*, no longer lists a shipped Output Shape or the
      value `practice, under the shapes convention` (decision C)
      (2026-11-29, `35c1ac8e`).
- [x] Output Shape is defined in the Backbone Idea. Every Borrow Table
      row, glossary entry and Defined Terms line that named the manual
      or the Idea-to-Output Model for it names the Backbone Idea. The
      Idea-to-Output Model's Output Shape and *governs* have landed,
      and its list of what waits no longer names them (2026-11-29,
      `2f5604e3`; its follower `2b28b920`).
- [x] The map's §8 row on how a Work Approach and an Output Shape
      divide an output ends here (decision B); its row on our own
      forms lands with the exchange manual (decision A) (2026-11-29,
      `4decb4f5`).
- [x] Each part the map's §9 lists for the manual has landed, or was
      judged not needed, and the commit that ends it names where
      (2026-11-29, `cd521300`).
- [x] The manual is gone, and every Living Text that named its path,
      sections or name names where each part now stands
      (`knowledge/backbone-ideas/one-home.md` §5, *When a home moves*)
      (2026-11-29, `cd521300`; a grep finds the path only in history,
      the map's snapshot rows and this Plan Step).
- [x] The idea-reread Approach on Trial ran on Output Shapes, the
      Backbone Idea and its Problem Domain Idea, its questions asked of
      the Backbone Idea too; each finding has its ending; the findings
      are counted by script (2026-11-29, 7 findings and 7 endings, S1
      to S7, listed in `da240685`, fixed in `21e86955`).

**Known already.** The commit-messages Agent Skill has no *Gates*
section, nor the idea-reread Approach on Trial; the own items stand
alone.

**At the close.**

- [x] Every link and path in the records resolves (2026-11-29, by
      script over the branch's added lines: all resolve but a Backend
      Repo's own paths, the map's snapshot rows and this Plan Step's
      goal).
- [x] Every ADR a record cites exists (2026-11-29, by script over the
      branch's added lines).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-11-29, the branch touches neither).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed (2026-11-29, by grep over
      the added lines; each hit still true).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-11-29, read as each commit was staged).
- [x] Every commit on `shapes-2026-11-29` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-11-29, 14 subjects before this commit, the longest 60).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-11-29, by script over the branch).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-11-29, both on their map rows, `57613469`).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept (2026-11-29: decision E's
      test, in the layers Backbone Idea, `e811fdd9`; the reread's, in
      its Uses, `92dbc660`).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-11-29, no line names Output Shapes or the manual; none
      changes).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*)
      (2026-11-29, the idea reread's note, `92dbc660`; its evaluation
      waits for its tenth use, TODO's item, `4cd02c74`).

Notes:
- Opened 2026-11-29, the thirteenth Plan Step of TODO's "Rewrite
  today's Maintainer Repo into the layers model, by the map", chosen
  by the reviewer: of the two manuals left before the conventions
  manual, shapes is the smaller, 345 lines against the exchange
  manual's 606, and fewer texts wait on it, 5 against 7. The text it
  needs first is the Tiers Model, for the manual's §4.1: the fact §4.1
  relies on has landed in Change, in keeping knowledge, §3.5 (the
  map's §9; the Tiers Model's §3.5). The TODO item stays: it is the
  whole rewrite.
- The texts it rewrites, by the map's §9: the manual. Its two items
  from TODO, the map's §8, are decided at the opening (decisions A and
  B).
- Decision A, at the opening, on the reviewer's word: our own forms do
  not become Output Shapes now. The manual's form goes with the
  conventions manual (the map's QUESTION-4); the CBC Run Reading's
  form is rewritten with the exchange manual, and the question is
  asked there. Rejected: deciding it now, which would make Output
  Shapes an idea keeping knowledge works by, with a Problem Domain
  Idea and an Adapted Case of ours, ahead of a need.
- Decision B, at the opening, on the reviewer's word: a Work Approach
  asks for what goes into an output, and never carries the output's
  form, which is the Output Shape's alone; both rest on CBC Run 3's
  case (ADR-0052). The reviewer's three cases of 2026-10-20, a part
  that is optional, a part considered and empty that says "none,
  because…", and a part never asked for as a fifth kind of difference,
  are open questions, untried. Rejected: writing the three as rules
  now.
- Decision C, at the opening, on the reviewer's word: the method's
  four Output Shapes lose `foundation: practice, under the shapes
  convention`, as the glossary files did at the writing manual's Plan
  Step, decision D. Rejected: keeping the lines until the method is
  rewritten, which would name a convention with no manual.
- Decision D, at the opening, on the reviewer's word: the names
  "Output Shapes" and "Output Shapes, in CBC backend design"; the title
  is the Defined Term, as "Defined Terms" is. A grep found no file
  under `knowledge/` by that name.
- Decision E, at the opening, on the reviewer's question: a Backbone
  Idea is an idea that can be said without a Problem Domain's details,
  even when one Problem Domain alone adapts it, as the layers
  Backbone Idea's definition, its §3.1 and its picture already hold,
  and as CBC design is planned. It replaces the map's QUESTION-7 test,
  both Problem Domains working by it today; §3.2's sentence that
  followed that test changes. Looking back and refinement, placed by
  the old test, are weighed at their next change (TODO, `bb95e25b`).
- Where each part goes, from the part check at the opening:
  - the opening statement: the Backbone Idea's first line;
  - *What it is for*: its need in the Backbone Idea's body; CBC Run
    3's case (ADR-0035) in the header's first sources;
  - *What this is made usable as*: the headers' "What stands on it":
    the Agent Rule, the method's four Output Shapes, `delivery/README.md`;
  - the CBC Run's seat: the Problem Domain Idea, and the Backend Kit's
    Adapted Understanding Text;
  - the Concept Deliverer's seat: shipping, a delivered copy edited,
    and nothing arriving by itself, Change, in keeping knowledge, §3
    and §3.5; a Backend Repo's own Output Shape offered back, Change's
    open question 5; its forms, decision A;
  - §1, §2, §3, §5.2: the Backbone Idea; §2.3 in new words, as the
    word convention goes; what each holds only in CBC backend design,
    its Plan Step Gate and its example, the Problem Domain Idea;
  - §3's folder: agent files, in CBC backend design, §5, already
    holds it;
  - §4, one group per file, and copies under the Delivery Pin: the
    Problem Domain Idea, pointing at the exchange manual's §3.4 until
    the exchange is rewritten;
  - §4.1: Change, in keeping knowledge, §3.5, already holds it;
  - §4.2: the two layers, the Backbone Idea; the Method Group's
    illustration, the Problem Domain Idea;
  - §4.3 and §5.1, the two pictures: go, judged not needed: by the
    manual's own line, they carry no fact the prose lacks;
  - *Why it arrives this way*: the Backend Kit's Adapted
    Understanding Text;
  - *What this does not cover*: the ideas' openings, naming their
    neighbours; the sort of `docs/baselines/` is the map's §8 row;
  - the Idea-to-Output Model's Output Shape, §2, and *governs*, §3.1:
    the Backbone Idea's §1.
- Its stages:
  1. the layers Backbone Idea's test, with its Change Walk, and the
     map's QUESTION-7 (decision E);
  2. the Backbone Idea, with its row; Output Shape's Borrow Table
     rows, glossary entries and Defined Terms line; the Idea-to-Output
     Model's list (decisions B, D);
  3. the Problem Domain Idea, with its row;
  4. the Backend Kit's Adapted Case: its Adapted Understanding Text,
     the Agent Rule without its Foundation Line, the method's four
     Output Shapes, the conventions manual's §1.3, with its Change
     Walk (decision C);
  5. the map's §8 rows (decisions A, B);
  6. the manual goes: the rename grep over its path, sections and
     name;
  7. the close, the idea-reread Approach on Trial first.
- Noticed for other ideas:
  - the cbc-framing Agent Skill hands over `templates/registry.md` to
    fill in, for the output the Invariant Slice Entry Shape governs:
    against decision B's rule, for the method's rewrite;
  - the approach-drafting Approach on Trial's stage 1 lists the parts
    of a Work Approach file, the form of its own output, in the Work
    Approach: for the idea of trying a new way of working.
