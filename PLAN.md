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

## Step: Move the Backend Kit's retrospective pair into layer 3  (the commit-messages Agent Skill)    [~]

Goal: the Backend Kit's two Adapted Cases for looking back stand whole
in layer 3: the retrospective and apply-retrospective Agent Skills
each beside its Adapted Understanding Text, under
`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/`;
their lessons reach the Maintainer Repo in Change's way; the old
words in them decided for the whole Backend Kit; a birth installs
each at the path a Backend Repo reads it from today.
Now: stage 4, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `retrospective-pair-2026-12-01`, if it
      has one, is cut from main, and nothing of the Plan Step was done
      on main (2026-12-01, cut at `f9da363c`, before the opening
      commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-01, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the Output Shapes Plan Step.

**The Plan Step's own items.**

- [x] `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/retrospective/`
      and `.../apply-retrospective/` each hold `understanding.md` and
      `SKILL.md`, and nothing else.
      `delivery/container/.claude/skills/retrospective/` and
      `delivery/container/.claude/skills/apply-retrospective/` are
      gone (decision 1)
      (2026-12-01, `47d14f90`: by `ls`, 2 files in each folder; both old folders gone).
- [x] Each `SKILL.md` differs from the Agent Skill at this Plan Step's
      opening commit only by: its header names
      `.claude/understanding/<name>.md`; its Decisions footer is gone;
      the old words of decision 3; the lines of decision 2; the one
      line of decision 4. No line of either says CBC Run, CBC Run Ask,
      Concept Deliverer, delivered-copies, "To the deliverer" or "the
      project", by `grep`
      (2026-12-01, `47d14f90`: 0 lines with the six words, by `grep -c`; 58 lines in, 74 out across the four files from the opening, by `git diff --stat`).
- [x] The retrospective Agent Skill's Stage 4 item 3 keeps only the
      Decisions Log's "rules in force now" list; item 4 names the
      Maintainer Repo as the one who writes a Plan Step Gate item into
      the playbook; item 5, the TODO line asking for the lessons to be
      applied, is gone; its decision rule names no exception
      (decision 2)
      (2026-12-01, `47d14f90`).
- [x] The apply-retrospective Agent Skill makes each lesson that lands
      in a Kit Copy a Copy Change under the change-a-kit-copy Agent
      Rule, decided at that Plan Step's gate; a Copy Change never run
      in the Backend Repo says so in its Change Record's "what
      happened". Its Stage 0 item reads "each Copy Change has its
      Change Record"; its Stage 4 item 5 keeps only its triage of
      TODO's own items (decision 2)
      (2026-12-01, `47d14f90`).
- [x] The two Agent Skills say a lesson only the Maintainer Repo can
      land stays in `RETRO.md`, and the Maintainer Repo reads it back
      from main. Neither uses Look for Lessons (decisions 2 and 4)
      (2026-12-01, `47d14f90`: the retrospective Agent Skill's Stage 4 item 4, the apply-retrospective Agent Skill's Stage 1; 0 lines with Look for Lessons, by `grep -c`).
- [x] "the next CBC Run" reads "the next Backend Repo", and the row
      status "next CBC Run only" reads "next Backend Repo only"
      (decision 3)
      (2026-12-01, `47d14f90`: on 8 and 3 lines, by `grep -c`).
- [x] The apply-retrospective Agent Skill's Stage 3 records check
      points at `PLAN.md`, *The Plan Step Form*, *At the close*, and
      no line uses Plan Step Form as a Name (decision 4)
      (2026-12-01, `47d14f90`: its 2 lines both titles inside a pointer).
- [x] Each understanding text's header names its `SKILL.md` beside
      it, and where it lands; neither says it moves "the first time
      the Backend Kit's files leave"; neither says anything decision 2
      makes untrue
      (2026-12-01, `1f241e88`: 0 lines with "first time", by `grep -c`; both bodies read against decision 2).
- [x] Every Defined Term the two `SKILL.md` files and their
      understanding texts use has an entry in the Backend Kit's terms
      text, `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md`,
      by script. The terms text is unchanged (decision 4)
      (2026-12-01, by script: 18 Names matched, the rest plurals, sentence starts and labels; all but Problem Domain, on a header line from before this Plan Step, which TODO's rename item already lists, on the reviewer's word; the terms text unchanged).
- [x] `delivery/installs/pure-seed.md` copies each `SKILL.md` to
      `.claude/skills/<name>/SKILL.md` and each `understanding.md` to
      `.claude/understanding/<name>.md`. Its copy lines, run into a
      scratch folder, land each file there (decision 1)
      (2026-12-01, `08f04bde`: run into a scratch folder, all 4 files landed, each identical by `cmp`).
- [x] Looking back, in CBC backend design, names the two Instruction
      Texts where they are kept, in its header's "What stands on it"
      (2026-12-01, `68731f39`).
- [x] Looking back, in CBC backend design, §5 holds the rule that a
      lesson that lands in a Kit Copy is made there as a Copy Change,
      and one only the Maintainer Repo can land stays in `RETRO.md`,
      read back from main, with a Fact Reference to Change for why;
      its Borrow Table lists every Defined Term the rule uses
      (decision 6; added at stage 3, after the gate was written)
      (2026-12-01, `68731f39`: Copy Change borrowed; the rule's other Defined Terms already in the table).
- [x] TODO's "Bring the Backend Kit's waiting files to Change's way"
      lists 5 Instruction Texts, without the pair, and each count in
      it is re-measured by `git grep`, saying how. The map's rows for
      the 2 files say where each went
      (2026-12-01, `2476818f`: 32 lines in 20 files and 6 lines in 6 texts; the same searches give 35 in 21 and 8 in 8 at `d836817b`).
- [x] `delivery/README.md` names where the pair is kept and copied
      from. `ARCHITECTURE.md` says nothing this move makes untrue
      (2026-12-01, `08f04bde`: §1 and §2.2; `ARCHITECTURE.md` §2.3 read, true of the 5 left, the pair never named there).
- [x] No Living Text points at
      `delivery/container/.claude/skills/retrospective/` or
      `delivery/container/.claude/skills/apply-retrospective/` but by
      a path in git, by `git grep`
      (2026-12-01, by `git grep`: only this gate's items and the map's row keys).
- [x] The layers of knowledge, in keeping knowledge, says nothing
      this move makes untrue
      (2026-12-01: its two lines on looking back read, in §3.3's tables; nothing changed).
- [x] TODO's rename item lists each old word this Plan Step decided
      (2026-12-01, `d836817b`).
- [x] `CHANGELOG.md`'s Unreleased section names the move, or the
      reviewer said it needs no entry
      (2026-12-01: the reviewer said it needs no entry, decision 8).

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves
      (2026-12-01, by script over the Plan Step's added lines: each resolves, but the old paths named on purpose and the map's deleted sources).
- [x] Every ADR a record cites exists
      (2026-12-01: ADR-0054, the one cited, exists).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-12-01: the worked example's two copies identical by `cmp`, untouched).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed
      (2026-12-01, by `grep` of the added lines: 7 hits, none about what this Plan Step changed).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-12-01: each staged change read against it before it was shown).
- [x] Every commit on `retrospective-pair-2026-12-01` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-12-01, by script: 6 subjects, longest 67, none past 70; this commit adds one).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-12-01, by script: no commit touches `.claude/` or `CLAUDE.md`).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-12-01: none noticed).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept
      (2026-12-01, this commit: two Ideas on TODO's rewrite item).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-12-01: read top to bottom; no line touches what this Plan Step changed, and each still passes).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*)
      (2026-12-01: none drafted or used).

Notes: opened 2026-12-01, the twenty-first Plan Step of TODO's
"Rewrite today's Maintainer Repo into the layers model, by the map",
and the first of the waiting files' parts after the Output Shapes.
The two Agent Skills: 145 and 157 lines, by `wc`; their understanding
texts were already in layer 3. In a Backend Repo they land at the
paths they land at today, so the pure playbook's pointer at
`.claude/skills/retrospective/SKILL.md` keeps working.
Decisions, each on the reviewer's word, before the opening:
1. each `SKILL.md` moves beside its `understanding.md`; a birth copies
   `SKILL.md` to `.claude/skills/<name>/SKILL.md` and
   `understanding.md` to `.claude/understanding/<name>.md`; each
   header points at its understanding text where it lands; the
   Decisions footers go, ADR-0054 already in both understanding
   texts' first sources;
2. a lesson that lands in a Kit Copy becomes a Copy Change, made by
   the apply-retrospective Agent Skill under the change-a-kit-copy
   Agent Rule, even when only the next Backend Repo uses it, and
   that Plan Step's gate decides it; a Copy Change never run here
   says so in its Change Record's "what happened", no new field; a
   lesson only the Maintainer Repo can land stays in `RETRO.md`,
   read back from main. The CBC Run Asks and the TODO line asking
   for the lessons to be applied go. Rejected: no Kit Copy changed,
   `RETRO.md` alone handed back, since a Kit Copy left as it is
   keeps saying the old thing
   (`knowledge/problem-domain-ideas/cbc-backend-design/change-in-cbc-backend-design.md`
   §2, *Changing a Kit Copy*);
3. the decided old words applied; "the next CBC Run" becomes "the next
   Backend Repo", as Looking back, in CBC backend design, says it in
   §2 and §6, decided for the whole Backend Kit;
4. no new entry in the terms text: the one Name without one, Plan Step
   Form, is pointed at as a title, its Name left to the records'
   forms Plan Step; decision 2's new lines say "reads it back from
   main", not Look for Lessons.
Decisions during the work, each on the reviewer's word:
5. RETRO.md's heading "Applied to <run>" reads "Applied to <repo>":
   "<run>" came from CBC Run (stage 1, `47d14f90`);
6. decision 2's reason gets a home in Living Text: a rule in Looking
   back, in CBC backend design, §5, the subject of how lessons are
   applied, over a section in the apply-retrospective understanding
   text, which holds only reasons that one Adapted Case relies on
   (stage 3, `68731f39`);
7. the birth's step 7 prompt names what the second seed commit holds:
   seven Agent Skills, the Output Shapes and their Agent Rule; it had
   not named the Agent Rule since the Output Shapes moved (stage 3,
   `08f04bde`).
8. `CHANGELOG.md` takes no entry: it is for those who pin a concept
   version, and the pair is neither derived from the concept nor
   checked against it (stage 3).
Found at the opening:
- old words, by `grep -c`, retrospective then apply-retrospective:
  CBC Run on 19 and 13 lines; CBC Run Ask on 2 and 2; Concept
  Deliverer on 2 and 0; delivered-copies on 0 and 3; "the project" on
  0 and 3;
- 5 lines of Living Text outside history point at the old paths, by
  `git grep`: the two understanding texts' and Looking back's headers,
  and the map's two rows;
- Glossary Name, Release and "the reviewer" stay: the first settled in
  `TODO-CONVERSATION-MEMORY.md` §37, the second the playbook's own
  Plan Step, the third not an old word in TODO's rename item;
- none of the map's §8 rows lands with the pair.
Stages:
1. the move, with decisions 1, 2, 3 and 4 in the moved files;
2. the understanding texts' headers;
3. the followers: the birth, Looking back's header,
   `delivery/README.md`, `ARCHITECTURE.md`, TODO and the map, the
   layers text, `CHANGELOG.md`;
4. the close.
Noticed for other ideas:
