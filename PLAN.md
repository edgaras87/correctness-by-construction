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

## Step: Rewrite the retrospective manual into the layers  (the commit-messages Agent Skill; the idea-reread Approach on Trial)    [~]

Goal: every part of the retrospective manual,
`docs/conventions/retrospective/`, stands at its layer, with the two
Agent Skills that wait on it, and the manual is gone; looking back is
a Problem Domain Idea of CBC backend design, adapted from no Backbone
Idea.
Now: stage 6, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `retrospective-2026-11-28`, if it has one, is cut
      from main, and nothing of the Plan Step was done on main
      (`.claude/rules/working-a-reading.md`, step 1)
      (2026-11-28, cut at `8bd5c81e`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-11-28, in the Plan Step's opening commit; the Approach on
      Trial before it was due at this opening, by its TODO item).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the map, `temp/rewrite-map.md` §9, *Every text*, and
      §10, *Shared questions*, and from the commit-plan manual's Plan
      Step; at the close, the idea-reread Approach on Trial,
      `.claude/approaches-on-trial/idea-reread.md`, drafted at this
      opening (2026-11-28, `981aea75`).

**The Plan Step's own items.**

- [x] A Problem Domain Idea one Problem Domain alone works by is
      adapted from no Backbone Idea, names none, and takes its own
      title: in the layers Backbone Idea's §3.2,
      `knowledge/backbone-ideas/layers-of-knowledge.md`, and in its
      Problem Domain Idea's §3.5, the title rule
      (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`)
      (decision A) (2026-11-28, `e091ab06`; the definition and the
      picture's key too).
- [x] Looking back is a Problem Domain Idea of CBC backend design,
      `knowledge/problem-domain-ideas/cbc-backend-design/looking-back-in-cbc-backend-design.md`,
      adapted from no Backbone Idea, with its row in §3.2.2's table of
      the layers document in keeping knowledge. It holds what holds
      for looking back in CBC backend design, a lived case only as
      the reason for a line, in its header's first sources
      (2026-11-28, `773451ed`).
- [x] The Backend Kit's retrospective and apply-retrospective Agent
      Skills, under `delivery/container/.claude/skills/`, are each the
      Instruction Text of an Adapted Case at layer 3, with its Adapted
      Understanding Text at
      `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/<the Agent Skill's name>/understanding.md`.
      Each stays where it is until the exchange is rewritten, points
      at the Maintainer Repo's texts by name, and carries no
      Foundation Line (2026-11-28, `4fd869ab`).
- [x] TODO's "Run this repo's retrospective, on trial" holds this
      repo's seat in its own Context, and names no manual (decision B)
      (2026-11-28, `452c4310`).
- [x] Each part the map's §9 lists for the manual has landed, or was
      judged not needed, and the commit that ends it names where
      (2026-11-28, `1077e84d`, its body).
- [x] The manual is gone, and every Living Text that named its path,
      sections or name names where each part now stands
      (`knowledge/backbone-ideas/one-home.md` §5, *When a home moves*)
      (2026-11-28, `1077e84d`: `ARCHITECTURE.md` and records, in CBC
      backend design; no agent file named it).
- [x] The idea-reread Approach on Trial ran on Looking back, in CBC
      backend design, and each finding has its ending; the findings
      are counted by script (2026-11-28: 4 by script, P1 to P4,
      listed in `0ca8bea8`, ended in `29d64aff`; question 2 changed
      first, `ffd99576`).

**Known already.** The commit-messages Agent Skill has no *Gates*
section, nor the idea-reread Approach on Trial; the own items stand
alone.

**At the close.**

- [x] Every link and path in the records resolves (2026-11-28, by
      script over the lines this Plan Step added: each resolves, but
      the deleted manual in PLAN's goal and a Backend Repo's
      `RETRO.md`).
- [x] Every ADR a record cites exists (2026-11-28, by script over
      the lines this Plan Step added: ADR-0054, 0057, 0084, 0090).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-11-28: both untouched; no other pair changed).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed (2026-11-28, by script:
      only standing phrases and quotes).
- [x] New and changed text meets `.claude/rules/writing.md` (2026-11-28: each changed
      sentence re-read; each new numbered title 30 characters or
      fewer, by script, but the findings list's, deleted here).
- [x] Every commit on `retrospective-2026-11-28` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-11-28, by script: 14 subjects with this one, longest 53,
      none past 70).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-11-28, by script: none).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-11-28: the one noticed, records naming looking back,
      stands, on the reviewer's word: records borrows looking back's
      moment, so it is the user).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept (2026-11-28: held in
      TODO as an Idea of the rewrite item, a borrowed moment's
      user; the idea reread's lessons in its Uses).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-11-28: read; this Plan Step changed no line of it).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*)
      (2026-11-28: the idea reread's note in `aabe8b90`; handed over
      by TODO's "Evaluate the idea-reread Approach on Trial").

Notes:
- Opened 2026-11-28, the eleventh Plan Step of TODO's "Rewrite today's
  Maintainer Repo into the layers model, by the map", chosen by the
  reviewer: the manual is the smallest left, 195 lines, and the text
  it needs first, the project-recording manual, is gone (the map's
  §9). The TODO item stays: it is the whole rewrite.
- The texts it rewrites, by the map's §9: the manual, and the Backend
  Kit's two Agent Skills that wait on it. Neither is held by this
  repo.
- Decision A, at the opening, on the reviewer's word: looking back is
  CBC backend design's alone, since this repo has never looked back
  (the map's QUESTION-7). Its Problem Domain Idea stands with no
  Backbone Idea, and the layers rules change to allow it. Rejected:
  a Backbone Idea, which breaks QUESTION-7; the idea only in the two
  Adapted Understanding Texts, which say why an Instruction Text is
  as it is and hold no idea.
- Decision B, at the opening, on the reviewer's word: this repo's
  trial of looking back stays, its seat in TODO's item, which becomes
  its only home. Rejected: dropping the trial; its trigger, the
  rewrite done, has not come.
- Where each part goes, from the part check at the opening:
  - the opening statement: the Problem Domain Idea's first line;
  - *What it is for*: its need in the body; CBC Run 3's case in the
    header's first sources;
  - *What this is made usable as*: the header's "What stands on it";
  - the CBC Run's seat: who decides what goes, since it sums up the
    Agent Skills; "no guide ships", and when it is reopened, to the
    Adapted Understanding Texts;
  - this repo's seat: TODO's item (decision B);
  - §1 to §4: the body; `RETRO.md` stays here, and records in CBC
    backend design points at it;
  - *Why it arrives this way*: the Adapted Understanding Texts;
  - *What this does not cover*: the opening, naming its neighbours;
  - *Where to look*: goes;
  - from commit sets' walk, applying a retrospective opens a Commit
    Plan: the body (the map's §9, the apply-retrospective row).
- Its stages:
  1. the layers rules (decision A);
  2. the Problem Domain Idea, with its row in the layers table;
  3. the Backend Kit's two Adapted Cases: the Adapted Understanding
     Texts, and each Agent Skill's header and pointers;
  4. TODO's trial item (decision B);
  5. the manual goes: the rename grep over its path, sections and
     name;
  6. the close, the idea-reread Approach on Trial first.
- Noticed for other ideas:
  - records, in CBC backend design, §3 and §4, names looking back,
    which uses it: "the look back at the end is not the plan's", and
    the playbook's third moment. The idea used names none of its
    users (`knowledge/backbone-ideas/one-home.md` §3, *A fact and its
    home*). Re-pointed in `1077e84d`. Ending, on the reviewer's
    word: all three lines stand. The plan's line is a boundary
    pointer; the playbook's two borrow looking back's moment, so
    records is the user.
