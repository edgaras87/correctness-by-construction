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
## Step: <title>  (<the Agent Skills, Agent Rules and other agent files it uses, if any>)    [~]

Goal: <one sentence: what is true when this Plan Step is done>
Now: <the Agent Skill Stage this Plan Step is in, or a stage its Notes list; one line>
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
is known lists its stages in its Notes: an Agent Skill's, those of a file
in `.claude/approaches-on-trial/`, or those of earlier work.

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
      a file in `.claude/approaches-on-trial/` that covers the work;
      or the stages its Notes list from earlier work. If none, the
      Plan Step covered it (`.claude/skills/cover-new-work/SKILL.md`).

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

## Step: Birth's idea lands in Change, and the delivery's map goes  (the commit-messages Agent Skill, the Foundation Check)    [~]

Goal: birth's idea, written until now only in the Pure Seed and the
delivery's Local Map, has its home in Change. `delivery/README.md` is
gone, and no line of Living Text points at it. The Pure Seed keeps its
steps, as our own until the birth item replaces them, and points at
Change for its idea.
Now: stage 6, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `pure-seed-2026-12-02`, if it has one,
      is cut from main, and nothing of the Plan Step was done on main
      (2026-12-02, cut at `f1e3e727`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-02, in the opening commit, `1c422286`).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the glossaries Plan Step ({D}).

**The Plan Step's own items.**

- [x] Change, in keeping knowledge, holds birth in a section of its
      own: a new Backend Repo receives every file of the Backend Kit it
      takes, Kit Copies and its own files, at one Kit Version, at once;
      the birth delivers and decides nothing, and the Backend Repo's
      agent finishes it; the birth writes the Backend Repo's list of
      Kit Copies, which is written, never copied. The line "Birth stays
      outside, as the start" points at that section. Each of the Pure
      Seed's idea lines, and of `delivery/README.md`'s §2, §4, §5 and
      §6, is landed there or in CBC backend design, or judged not
      needed, each with its reason in the Notes (2026-12-02, `8be715b3`;
      the sort at stage 4, `c78c3093`).
- [x] Change, in CBC backend design, holds what a birth is for a
      Backend Repo: every Kit Copy arrives at birth, an Agent Skill for
      a later Plan Step too, since its Stage 0 refuses to start before
      its inputs exist; the Entry File and `README.md` arrive written,
      for the stance a Backend Repo can only receive; the Entry File
      lands in `.claude/`, since the root is the app's; the playbook's
      Plan Steps are filled into `PLAN.md`, and no playbook file is
      delivered; `concept/` lands at `docs/concept/`; a Backend Repo on
      another stack takes none of the stack's Agent Skills.
      ~~Its header names the Pure Seed as what stands on it.~~ Struck:
      the Pure Seed is a source of birth's idea, never built on it
      (decision 3) (2026-12-02, `8cf8a078`).
- [x] No new Defined Term, or each one searched for a collision and
      defined at the highest layer it holds (the defined-terms Agent
      Rule, rules 4 and 5) (2026-12-02: none coined; the CBC backend design
      text borrows the 4 it newly uses).
- [x] Every section renumbered in the two Change texts has each Fact
      Reference to it fixed, by `git grep` of the old number and title
      (2026-12-02: 4 to §6's question 5, 2 to §5, *Its Adapted Cases*; none
      left to the old numbers).
- [x] `delivery/installs/pure-seed.md` opens by saying it is our own
      steps for a birth, kept until TODO's "Write the birth Agent Skill
      while the first Backend Repo is born", and points at Change for
      the idea in place of its own idea lines. It names no
      `delivery/README.md`. Its steps are unchanged; run whole into a
      scratch folder, each seed commit is made, as at the glossaries
      Plan Step's close (2026-12-02, `c78c3093`: 4 seed commits, main at the
      hygiene commit, its worktree equal to the branch tip, 81 files).
- [x] `delivery/README.md` is gone. By `git grep` outside history,
      `delivery/README` stands on no line of Living Text.
      `ARCHITECTURE.md` points at `kit-files.md` or Change where it
      pointed at it, and its §2.4 no longer lists it.
      `docs/models/tiers.md` points at Change, under the Foundation
      Check (2026-12-02, `c78c3093`; the codemap's `delivery/` tree too).
- [x] The map's §9 rows for `delivery/README.md` and the Pure Seed say
      where each part landed, and that the Pure Seed's steps stay as
      ours until the birth item; §3's row for making a birth says its
      idea's home. The rewrite item's Ideas take this Plan Step's
      lessons, if any (2026-12-02, `9c1ebb41`; the lesson at the close).
- [x] TODO's birth item says birth's idea is in Change, and what the
      birth Agent Skill then keeps of the Pure Seed: the steps, never
      the idea (2026-12-02, `9c1ebb41`).
- [x] On each line this Plan Step changes, a word the rename item has
      decided is applied; every other old word stays with the rename
      pass (2026-12-02: the decided words are the Backend Kit's; the Pure
      Seed's new lines say Backend Repo and Maintainer Repo).
- [x] `CHANGELOG.md` is unchanged (ADR-0039). An ADR only if a
      decision beyond the map's plan is taken (2026-12-02: none; decisions 2
      to 4 follow the map's §9 and §10).

**Known already.** The commit-messages Agent Skill has no *Gates*
section. The Foundation Check's steps are met at each commit that
stages `docs/models/`; the own items stand alone.

**At the close.**

- [x] Every link and path in the records resolves (2026-12-02, by script:
      each path a changed line names exists, but a Backend Repo's
      landing paths and the files this Plan Step removed).
- [x] Every ADR a record cites exists (2026-12-02, by script: 7).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill (2026-12-02,
      `cmp`: identical).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed (2026-12-02, by script: one
      "today's exchange", the old exchange's name).
- [x] New and changed text meets `.claude/rules/writing.md` (2026-12-02).
- [x] Every commit on `pure-seed-2026-12-02` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-12-02, by script: 5 so far, longest 56).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-12-02, by script: none touches `.claude/` or `CLAUDE.md`).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-12-02: the codemap, a lesson on the rewrite item; stage 4's
      grown commit, for the devlog).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept (2026-12-02: one, an Idea on
      TODO's rewrite item).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-12-02: unchanged; no line names the delivery's map).

Notes: opened 2026-12-02, a Plan Step of TODO's "Rewrite today's
Maintainer Repo into the layers model, by the map", chosen by the
reviewer: the last two files of `delivery/`. The TODO item stays: it
is the whole rewrite.
At the opening, by `git grep` outside history: `delivery/README.md`
is named on 4 lines of `ARCHITECTURE.md`, 1 of `docs/models/tiers.md`,
1 of the Pure Seed, 1 of the model-placing Approach on Trial, and 3 in
`temp/`. Outside `temp/` and its own file, the Pure Seed is named on
16 lines: 3 in the README, and 13 that stay true.
Decisions:
1. on the reviewer's word: birth's idea lands in Change, the README
   goes, and the Pure Seed keeps its steps, pointing at Change. Its
   known step bugs, step 2's footer strip and step 6's check, stay on
   the birth item, which rewrites the steps. This also lets the
   rewrite close before the birth: the Pure Seed counts as landed,
   its idea in Change, its steps ours by choice. Weighed: the same,
   with the step bugs fixed now; the README alone, its birth facts
   moved into the Pure Seed, leaving birth with no home in the layers;
2. the agent's, for the reviewer at the first review: birth's idea
   lands at layer 2 only, not 1. Change, the Backbone Idea, names no
   birth arrow: birth is keeping knowledge's own, layer 3 to layer 4
   (Change, in keeping knowledge §2, *The arrows*). The Pure Seed
   stays at `delivery/installs/pure-seed.md`: moving it changes 13
   pointers for a file the birth removes. Agreed by the reviewer;
3. on the reviewer's word: neither Change text names the Pure Seed as
   what stands on it. It was not written from Change: Change takes
   birth's idea from it, so it is a first source. The birth's Agent
   Skill joins the headers when it is written;
4. on the reviewer's word: birth stays a section of Change, not an
   idea of its own, as the map's §10 has it. Change already names
   birth among its arrows; an idea of its own would need a Backbone
   Idea above it, and none holds birth. It becomes one if birth grows
   rules apart from change, such as choosing among several kits.
Where each idea line went, at stage 4. "KK §4" is Change, in keeping
knowledge, §4; "CB §4" is Change, in CBC backend design, §4:
- the Pure Seed's opening: delivers everything and decides nothing,
  the agent finishes, only mechanical fills, no entry of ours, no
  earlier conclusions, born from this repo alone, the footer cut: KK
  §4. The playbook fill, no playbook file, the two files arriving
  written: CB §4. The Receipt Branch, the Delivery Pin in the
  subjects, where the files come from: kept, as how the steps do it;
- the Pure Seed's placeholder name, "the CBC Run Briefing brings the
  real name": not needed. A Backend Repo born from an Exploration
  Repo has its name before birth (TODO's birth item);
- the README's §1, the tree: not needed, `kit-files.md`'s, which
  lists each file, where it lands and its kind;
- §2.1, own from birth: KK §4, *What arrives*. §2.2, the Kit Copies:
  already Change's §3.1 and §3.6; an Agent Skill Template travels with
  its Agent Skill, as `kit-files.md` lists. §2.3, the Delivery Fill:
  CB §4, *The plan arrives filled*;
- §3, the concept's place: CB §4, *Where two of them land*;
- §4: the Entry File in `.claude/` and the two written files, CB §4;
  `.claude/kit-version.md` written, never copied, KK §4;
- §5: the Backend Repo's own decisions and briefs, KK §4's "decides
  nothing"; the archive repo's agent definitions, not needed, history
  (ADR-0006); another stack, CB §4;
- §6: all at once, one Kit Version, KK §4; Stage 0 refusing, CB §4;
  the Plan Steps from the playbook, CB §4; infra-serve arriving
  unplanned, not needed, its own trigger says it.
Its stages:
1. the opening;
2. Change, in keeping knowledge: the birth section, renumbered
   pointers;
3. Change, in CBC backend design: the birth section, its header;
4. the Pure Seed's opening; `delivery/README.md` gone; the Pure Seed
   run whole;
5. the followers: `ARCHITECTURE.md`, `docs/models/tiers.md` under the
   Foundation Check, the map, TODO's birth item;
6. the close.
Noticed for other ideas:
- `ARCHITECTURE.md`'s codemap still listed `delivery/container/`,
  `method/` and `spring-postgres/`, emptied by the glossaries Plan
  Step, whose gate checked names of files and folders, not the
  codemap's tree. Fixed at stage 4; a lesson for the rewrite item's
  Ideas at the close.
- stage 4 moved `ARCHITECTURE.md` and `docs/models/tiers.md` from
  stage 5 into its own commit: removing the README moves its facts,
  and the Foundation Check's *A moved section* fixes what points at
  them in that commit.
