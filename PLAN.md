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
     form, knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/plan/playbook.md, adapted to this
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

## Step: Move the PLAN Record Stub and the playbook into layer 3  (the commit-messages Agent Skill)    [~]

Goal: the PLAN Record Stub and the playbook sit together in the
Backend Kit's `plan/` folder in layer 3. A Backend Repo is born with
its Plan Steps as before, its plan naming the playbook at the Kit
Version. Each of its Plan Steps' closes decides the Copy Changes
made in it.
Now: stage 7, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `plan-playbook-2026-12-02`, if it has
      one, is cut from main, and nothing of the Plan Step was done on
      main.
- [x] This Plan Step Gate was written before the work started.
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the Record Stubs' move in records' Plan Step and
      the Kit Copy list's Plan Step.

**The Plan Step's own items.**

- [x] `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/plan/`
      holds `PLAN.md` and `playbook.md`, moved by `git mv`.
      `delivery/container/PLAN.md` and `delivery/fills/` are gone
      (decision 1).
- [x] `kit-files.md` lists both under §1, *In layer 3*, at their new
      paths, each the Backend Repo's own, and §2 no longer lists
      them. None missed and none extra, by script against
      `git ls-files`.
- [x] `PLAN.md` changes in two places only: its pointer to its
      why reads as the other Record Stubs' do, and its "Steps from:"
      placeholder names the playbook at the Kit Version (decisions 2
      and 3).
- [x] `playbook.md`'s header says what it is, what it stands on, what
      stands on it, how it is edited, and its story, as
      `kit-files.md`'s header does. It names no concept version and
      cites none of ADR-0003, ADR-0005 and ADR-0009. No "Playbook
      version:" line stands in it. The pointer in its Plan Step
      Form's comment reads as the Record Stubs' do (decisions 2 and
      3).
- [x] The playbook's *At the close* holds an item: each Copy Change
      made in the Plan Step is decided by the human, kept, edited or
      reversed, its Change Record with it, or one line says none was
      made; it points at change-a-kit-copy's rule 7. A note under the
      list says how: the Kit Copies `.claude/kit-version.md` lists
      compared against main, each Copy Change shown with its Change
      Record, a reason shared by several written once (decision 4).
- [x] Change, in CBC backend design §4 points at the playbook's
      *At the close* for *At the gate*, not at the map. Its §5 holds
      the open question of an Agent Skill for it, its trigger the
      first gate where the item is not enough (decision 4).
- [x] Records, in CBC backend design §6 holds the open question of how
      much a Backend Repo records against what it builds, CBC Runs 4
      and 6's numbers its reason, its trigger the first Backend Repo's
      retrospective (decision 5).
- [x] `delivery/installs/pure-seed.md` copies `PLAN.md` from `plan/`,
      reads the playbook from `plan/playbook.md`, and fills "Steps
      from:" with the Kit Version. Its step 6 check says so. Run whole
      into a scratch folder: PLAN's STEPS region equals `playbook.md`
      from *The Plan Step Form* down, and "Steps from:" names the
      Delivery Pin's commit (decision 3).
- [x] No Living Text names `delivery/container/PLAN.md`,
      `delivery/fills/` or `cbc-run-pure-playbook`, by `git grep`,
      but history, the frozen sources in `temp/`, and the held
      baseline in `docs/baselines/`. The map's two rows say where
      each landed.
- [x] `CHANGELOG.md` is unchanged, and no ADR is written
      (`CHANGELOG.md`, its header comment; ADR-0039).

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves.
- [x] Every ADR a record cites exists.
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill.
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed.
- [x] New and changed text meets `.claude/rules/writing.md`.
- [x] Every commit on `plan-playbook-2026-12-02` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept.
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*).

Notes: opened 2026-12-02, a Plan Step of TODO's "Rewrite today's
Maintainer Repo into the layers model, by the map", chosen by the
reviewer: the last two of the Backend Kit's records texts still in
`delivery/`; the texts they need first are done, and the map's
`concept/` need waived on 2026-12-01; they ship at birth. The other
seven Record Stubs moved on 2026-11-27 (`ecf290b8`).
Decisions, each on the reviewer's word, before the opening:
1. one folder, `keeping-knowledge/plan/`: `PLAN.md`, named as it
   lands, and `playbook.md`, named after its idea. The playbook only
   fills the plan at birth, and the Pure Seed reads both in one step.
   Weighed: two folders, `plan/` and `playbook/`; TODO's "Does the
   playbook need a convention of its own?" waits for a second typed
   playbook, which can split the folder then;
2. `PLAN.md` changes only its pointer to its why, as the other
   Record Stubs' did; its body keeps today's names until the rename
   item. `playbook.md`'s header is never shipped, so it takes
   `kit-files.md`'s form; how a lesson lands stays in it, since
   records in CBC backend design §4, item 4 points there. Dropped:
   the concept version and ADR-0003 and ADR-0005, since no repo pins
   the concept (the map's QUESTION-3); ADR-0009, the delivery's shape;
   the Pure Seed's step number;
3. the playbook's own version goes. A Kit Version is the Maintainer
   Repo commit the Backend Kit stood at, and the playbook is part of
   it, so it names the playbook's text; the Pure Seed's pin and Kit
   Version are one commit already. Weighed: keep v11, a count of
   rounds of lessons, raised by hand, its brackets already stale.
   Records in CBC backend design, "names which playbook, at which
   version", stays true;
4. *At the gate* is an item of the playbook's *At the close*, with a
   note on how, pointing at change-a-kit-copy's rule 7, which loads
   only when a Kit Copy is touched. Weighed: an Agent Skill of its
   own, a new Adapted Case before any Backend Repo has made a Copy
   Change. Its open point in Change, in CBC backend design §5;
5. how much a Backend Repo records is an open question of records,
   in CBC backend design §6, its subject, not the playbook's. The
   retrospective Agent Skill's Stage 0, step 3 already measures words
   of records against lines of code. Its words left TODO on
   2026-11-26, in git at `f83d146b:TODO.md`. Weighed: a cap in the
   playbook now, ahead of evidence; back to TODO.
Found at the opening, by `git grep` but history:
- `delivery/container/PLAN.md`: 2 lines, in `kit-files.md` and the
  map;
- the playbook's path: 26 lines in 9 files: the Pure Seed 4,
  `delivery/README.md` 2, `ARCHITECTURE.md`, our `PLAN.md` and
  `kit-files.md` 1 each; the map 5, the two simulations in
  `temp/common-ground/` 11, the held baseline 1;
- the playbook's version: the Pure Seed's 3 commands that read or
  write it, at its lines 247 to 252, and its step 6 check, which
  names "the version the playbook's version line gives"; the
  playbook's version line; the Record Stub's "Steps from:"
  placeholder;
- both land outside change-a-kit-copy's `paths:`, and neither is a
  Kit Copy.
Stages:
1. the opening;
2. the move: `git mv`, `kit-files.md`, the Pure Seed's paths, and
   every other pointer at the old paths, as the Foundation Check's
   *A moved section* asks; run whole (decision 1);
3. the headers and the version: the two headers, the version line,
   the Pure Seed's "Steps from:" and its check, run whole again
   (decisions 2 and 3);
4. *At the gate*: the playbook's item and note; Change, in CBC
   backend design §4 and §5 (decision 4);
5. records in CBC backend design §6 (decision 5);
6. the followers of stages 3 to 5, found by grep;
7. the close.
Stage 6 found nothing to change: every follower of stages 3 to 5
still read true, by `git grep`.
At the close, by script: the paths the branch added resolve, but
where a file lands in a Backend Repo, short names, and the old paths
this Plan Step names; the map keeps its rows as they stood at
`491e673e`, its two rows saying where each landed. 5 subjects,
longest 51, none past 70. No commit holds agent paths.
Noticed for other ideas: none.
