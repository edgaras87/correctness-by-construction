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

## Step: Move the Backend Kit's visual-comparison Agent Skill into layer 3  (the commit-messages Agent Skill)    [~]

Goal: the Backend Kit's Adapted Case for visual comparison stands
whole in layer 3: the visual-comparison Agent Skill beside its
Adapted Understanding Text, under
`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/`; the
old words in it gone; a birth installs it at the path a Backend Repo
reads it from today.
Now: stage 4, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `visual-comparison-2026-12-01`, if it
      has one, is cut from main, and nothing of the Plan Step was done
      on main (2026-12-01, cut at `3d812d8c`, before the opening
      commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-01, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the retrospective pair's Plan Step.

**The Plan Step's own items.**

- [x] `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/visual-comparison/`
      holds `understanding.md` and `SKILL.md`, and nothing else.
      `delivery/container/.claude/skills/visual-comparison/` is gone
      (decision 1)
      (2026-12-01, `aee8e579`: by `ls`, 2 files in the folder; the old folder gone).
- [x] `SKILL.md` differs from the Agent Skill at this Plan Step's
      opening commit only by: its header names
      `.claude/understanding/visual-comparison.md`; its Decisions
      footer is gone; the lines of decision 2. No line of it says CBC
      Run, Idea Model or "this project", by `grep -i`
      (2026-12-01, `aee8e579`: 0 lines with the three, by `grep -ci`; 8 lines in, 23 out from the opening, by `git diff --stat`).
- [x] §4's sequenceDiagram case speaks of the Maintainer Repo's
      read-only reading of a Backend Repo, in our own copy's words; its
      next-to-last case begins "A model written in prose"; §5 says
      "this Backend Repo" (decision 2)
      (2026-12-01, `aee8e579`).
- [x] The understanding text's header names its `SKILL.md` beside it,
      and where it lands; names ADR-0027, ADR-0028 and ADR-0030 as the
      decisions behind it; and no longer says it moves "the first time
      the Backend Kit's files leave" (decision 1)
      (2026-12-01, `e2fa67f2`; its opening line reads "this Backend Repo's agent", the decided word).
- [x] Every Defined Term `SKILL.md` and its understanding text use has
      an entry in the Backend Kit's terms text,
      `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md`,
      by script, but those TODO's rename item names as having none.
      The terms text is unchanged
      (2026-12-01, by script: every Name matched but Backbone Idea, on a header line, which TODO's rename item already lists; the rest titles and sentence starts; the terms text unchanged).
- [x] `delivery/installs/pure-seed.md` copies `SKILL.md` to
      `.claude/skills/visual-comparison/SKILL.md` and `understanding.md`
      to `.claude/understanding/visual-comparison.md`, in the second
      seed commit. Its copy lines, run into a scratch folder, land each
      file identical to its source. Its step 7 prompt names eight Agent
      Skills (decision 1)
      (2026-12-01, `ffa1f07e`: run into a scratch folder after the container's copy, both files landed, each identical by `cmp`, and the pair's 4 too).
- [x] `delivery/README.md` names where the Agent Skill is kept and
      copied from, and its list of pinned copies places it.
      `ARCHITECTURE.md` says nothing this move makes untrue
      (2026-12-01, `ffa1f07e`: §1 and §2.2; `ARCHITECTURE.md` §2.3 read, true of commit-messages and commit-plan, the Agent Skill never named there).
- [x] No Living Text points at
      `delivery/container/.claude/skills/visual-comparison/` but by a
      path in git, by `git grep`
      (2026-12-01, `efb2dc17`, by `git grep`: only this gate's items, the map's row key, and the first source, now in git at `628d340c`).
- [x] TODO's "Bring the Backend Kit's waiting files to Change's way"
      lists 4 Instruction Texts, without this one, and each count in
      it is re-measured by `git grep`, saying how. The map's row for
      the file says where it went
      (2026-12-01, `efb2dc17`: 5 lines in 5 texts, against 6 in 6 at `3d812d8c`; 32 lines in 20 files naming the delivered-copies Agent Rule, unchanged).
- [x] The layers of knowledge, in keeping knowledge, says nothing
      this move makes untrue
      (2026-12-01: its three rows on visual comparison read, in §3's tables; nothing changed).
- [x] Our own copy, `.claude/skills/visual-comparison/SKILL.md` and
      `.claude/understanding/visual-comparison.md`, is unchanged
      (2026-12-01, by `git diff` from `3d812d8c`: no change).
- [x] `CHANGELOG.md` is unchanged: no entry, on the reviewer's word
      (decision 3)
      (2026-12-01, by `git diff` from `3d812d8c`: no change).

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves
      (2026-12-01, by script over the Plan Step's added lines: each resolves, but the old paths named on purpose and the map's deleted sources).
- [x] Every ADR a record cites exists
      (2026-12-01: ADR-0027, ADR-0028, ADR-0030 and ADR-0039, the ones cited, exist).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-12-01: the worked example's two copies identical by `cmp`, untouched).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed
      (2026-12-01, by `grep` of the added lines: 5 hits, all in this Plan Step, which leaves at the close).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-12-01: each staged change read against it before it was shown).
- [x] Every commit on `visual-comparison-2026-12-01` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-12-01, by script: 5 subjects, longest 68, none past 70; this commit adds one).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-12-01, by script: no commit touches `.claude/` or `CLAUDE.md`).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-12-01, this commit: the birth's step 6, an Idea on TODO's birth item).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept
      (2026-12-01, this commit: one Idea on TODO's rewrite item widened; lesson 2 not written, on the reviewer's word).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-12-01: read top to bottom; no line touches what this Plan Step changed, and each still passes).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*)
      (2026-12-01: none drafted or used).

Notes: opened 2026-12-01, the twenty-second Plan Step of TODO's
"Rewrite today's Maintainer Repo into the layers model, by the map",
and the first of the shared five. The Agent Skill: 163 lines, by
`wc`; its understanding text was already in layer 3. In a Backend
Repo it lands at the path it lands at today.
Decisions, each on the reviewer's word, before the opening:
1. `SKILL.md` moves beside its `understanding.md`; a birth copies
   `SKILL.md` to `.claude/skills/visual-comparison/SKILL.md` and
   `understanding.md` to `.claude/understanding/visual-comparison.md`,
   in the second seed commit, as the retrospective pair; the header
   points at its understanding text where it lands; the Decisions
   footer goes, and its ADRs, ADR-0027, ADR-0028 and ADR-0030, join the
   understanding text's header as the decisions behind it; the step 7
   prompt names eight Agent Skills;
2. §4's sequenceDiagram case takes our own copy's words: the
   Maintainer Repo's read-only reading of a Backend Repo, which writes
   nothing in it, since CBC Run Reading is retired for the whole
   Backend Kit; "An Idea Model written in prose" becomes "A model
   written in prose", the case needing no Name; §5's "this project"
   becomes "this Backend Repo", already decided. Left as they are:
   step 4's "a project", plain English; §4's "the rule the exchange
   existed to keep", a past case. No new word is decided;
3. no `CHANGELOG.md` entry: the Agent Skill comes from a convention,
   not the concept, and a change of the delivery is none
   (`CHANGELOG.md`, its header comment; ADR-0039).
Decisions during the work, each on the reviewer's word:
4. the three lines pointing at the old path follow in stages 2 and 3,
   on this branch, as the retrospective pair's did, though the
   Foundation Check's *A moved section* asks for the move's commit;
5. lesson 1: the rewrite item's Idea on the step 7 prompt widens to
   the step 6 check;
6. lesson 2, the Foundation Check against the stages: nothing
   written, since `main` takes the branch whole and the moves left
   come within this rewrite.
Found at the opening:
- old words, by `grep -c`: CBC Run on 2 lines; Idea Model on 1;
  "this project", by `grep -ci`, on 2; Concept Deliverer and
  delivered-copies on 0;
- 3 lines of Living Text outside history point at the old path, by
  `git grep`: the understanding text's header, the first sources of
  Visual comparison, in CBC backend design, and the map's row;
- the Fact References "visual comparison, kept in the Maintainer
  Repo" stay, as the visual-comparison manual's Plan Step decided
  (its decision C);
- none of the map's §8 rows lands with the Agent Skill;
- our own copy already stands in layer 4, in `.claude/`.
Stages:
1. the move, with decisions 1 and 2 in the moved file;
2. the understanding text's header;
3. the followers: the birth and its prompt, `delivery/README.md`,
   `ARCHITECTURE.md`, the Problem Domain Idea's first sources, TODO
   and the map, the layers text;
4. the close.
Noticed for other ideas:
- the birth's step 6 still says the second seed commit holds "the
  method and stack Agent Skills with the method's Output Shapes and
  their Glossary Names", untrue since the retrospective pair moved:
  for TODO's birth item, beside the Pure Seed's other misses.
