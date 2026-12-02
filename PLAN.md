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

## Step: Refinement becomes our own Adapted Case  (the commit-messages Agent Skill, the Foundation Check)    [~]

Goal: refinement, held until now only in
`.claude/approaches-on-trial/refinement.md`, is this repo's own
Adapted Case at layer 4: an Adapted Understanding Text in
`.claude/understanding/` and its Instruction Text in `.claude/`. No
Backbone Idea or Problem Domain Idea of refinement is written. The
Approach on Trial file is gone, and no line of Living Text points at
it.
Now: stage 6, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `refinement-2026-12-02` is cut from main,
      and nothing of the Plan Step was done on main (2026-12-02, cut
      at `35424300`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-02, in the opening commit, `ca365e3c`).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the New knowledge Plan Step (2026-12-02, `ca365e3c`).

**The Plan Step's own items.**

- [x] `.claude/understanding/` holds refinement's Adapted Understanding
      Text. It says what refinement is for, and why each stage is as
      it is. It defines Finding Kind, Refinement Round and Refinement
      Layer in its §1. Its header names the Approach on Trial file in
      git at its last commit as its first source, with the first
      refinement's file as the case behind its lines (2026-12-02,
      `37638791`).
- [x] `.claude/` holds its Instruction Text: the stages, in order, each
      pointing at its understanding text for why. Its form, Agent Skill
      or other, and its name are chosen at stage 2, each with its
      reason in the Notes. It names no file that is gone (2026-12-02:
      decision 4; the refine-old-text Agent Skill, `37638791`).
- [x] Neither text holds refinement on trial: no *Settled when*, no
      "on trial" mark (`knowledge/backbone-ideas/new-knowledge.md` §2,
      *What new knowledge is*). Each question of *Not known yet* is an
      open question of the understanding text, with its trigger, or
      goes to the TODO item that holds its subject, or is judged not
      needed (2026-12-02: 6 open questions, each with its trigger; one
      to TODO's item on checks that keep text true, `64111b28`; one
      answered by the first refinement's close, `0f8544e`).
- [x] Each part of the Approach on Trial file is placed by its subject:
      in one of the two texts, in the text that already holds its
      subject, or judged not needed. Each with its reason in the
      Notes (2026-12-02, decisions 2 and 3).
- [x] Both texts meet the defined-terms Agent Rule: a Borrow Table, no
      Defined Term used before it is defined or borrowed, and each new
      one searched for a collision (rules 4 and 5) (2026-12-02, by
      script: every term used is defined or borrowed; the 3 new ones
      collide with nothing, their glossary twins repointed).
- [x] `.claude/approaches-on-trial/refinement.md` is gone. By
      `git grep` outside history, its path stands on no line of Living
      Text: TODO's two pointers and the glossary's three entries point
      at the new home (2026-12-02, `cc27a7a3`, `64111b28`; by
      `git grep`, it stands only where it is named as gone or as a
      source in git: this gate, ADR-0094, the map's row and the
      understanding text's header).
- [x] TODO's "Decide whether looking back and refinement each get a
      Backbone Idea" has refinement's half answered: no Backbone Idea
      until a lesson raises one (decision 1). The item keeps looking
      back's half, with its trigger (2026-12-02, `2723253c`).
- [x] The map's §9 row for refinement and §3's row say where it landed.
      The rewrite item's Ideas take this Plan Step's lessons, if any
      (2026-12-02, `2723253c`: one lesson).
- [x] On each line this Plan Step changes, a word the rename item has
      decided is applied; every other old word stays with the rename
      pass (2026-12-02: its decided words are the Backend Kit's, and no
      changed line uses one).
- [x] `CHANGELOG.md` is unchanged (ADR-0039). Decision 1 goes past the
      map's plan, so an ADR records it (2026-12-02: unchanged;
      ADR-0094, `e1467dd3`).

**Known already.** The commit-messages Agent Skill has no *Gates*
section. The Foundation Check stages no `docs/models/` or `concept/`
here; its *A moved section* part governs the file that goes. The own
items stand alone.

**At the close.**

- [x] Every link and path in the records resolves (2026-12-02, by
      script over the branch's added lines: every path, section title
      and commit hash, but the gone file, named as gone).
- [x] Every ADR a record cites exists (2026-12-02, by script: the 5
      the branch cites).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-12-02: no copy touched).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed (2026-12-02, by `grep` of
      the added lines: none about refinement).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-12-02: titles by script, the stage headings exempt).
- [x] Every commit on `refinement-2026-12-02` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-12-02, by script: 7 subjects, longest 50, none past 70).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-12-02, by script: 2 agent commits, 5 project ones).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-12-02: none noticed).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept (2026-12-02: one, as an
      Idea on the rewrite item, `2723253c`).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-12-02: no line names refinement; none changed).

Notes: opened 2026-12-02, a Plan Step of TODO's "Rewrite today's
Maintainer Repo into the layers model, by the map", chosen by the
reviewer: refinement, the only group of the map with work still
open. The records' forms were weighed first, and found landed at the
project-recording Plan Step (`35424300`). The TODO item stays: it is
the whole rewrite.
At the opening, by `git grep` outside history: the file's path
stands on 2 lines of `TODO.md`, 3 of `docs/glossary.md` and 1 of the
map. Finding Kind stands in `TODO.md`, `TODO-CONVERSATION-MEMORY.md`,
the glossary and the map; Refinement Round in `TODO.md`, the
glossary and the map; Refinement Layer in the glossary alone. No row
of the map's §8 names refinement. Two TODO items wait on a later
refinement, the readability pass and the Levels Finding Kind; their
triggers do not fire here.
Decisions:
1. on the reviewer's word: refinement is our own Adapted Case only,
   at layer 4, with no Backbone Idea or Problem Domain Idea. It has
   one use, in one Problem Domain, and a new text names its own work
   and is made general only by a lesson
   (`knowledge/backbone-ideas/new-knowledge.md` §6, *What a new text
   holds*). Weighed: the map's plan, an idea at layer 1 or 2, which
   writes a general idea from one use.
2. on the reviewer's word, stage 2's part check, each part of the file
   by its subject:
   - the Instruction Text: the opening; what a repo holds while a
     refinement runs, its Plan Step and its file in `temp/`; §1, what
     it reads; §2.1 to §2.10, the stages, as steps in order;
   - the understanding text: *What it is for*; each stage's *Found* or
     *Lived* note, as the why of its rule; §1.1's 3 words, as its
     Defined Terms; *What this does not cover*, as a line naming its
     neighbours' homes;
   - its open questions, each with its trigger: 6 of §3's 8, the
     order, when one comes again, whether the 3 Refinement Rounds
     hold, whether the full reads paid, whether the design change in
     place fits every Plan Step, whether its file needs an Output
     Shape. "Whether a Commit Set written from the list holds" is
     checked against the first refinement's close at stage 3: answered
     there, its answer goes into the text and the question leaves;
   - its header, as the cases behind its lines: *Uses*, the eval of
     2026-09-30, CBC Run 3's RETRO D2;
   - TODO's "Decide how texts are checked to stay true after the
     rewrite": §3's "whether a refinement is the second check on text
     kept true", the subject that item holds;
   - not needed: "on trial" and *Settled when*, since no text is held
     on trial (`knowledge/backbone-ideas/new-knowledge.md` §2, *What
     new knowledge is*); *The seats*, since no CBC Run is born now and
     a Backend Repo's own work is New knowledge's; *Why it arrives this
     way*; the Change Walk line of *What this is made usable as*.
   Old words in the stage rules, such as "manual", change to what
   stands now;
3. on the reviewer's word: the Instruction Text keeps §2.2's rule
   alone, sources before what derives from them, every file in one
   Refinement Layer, the reviewer confirming. Its six Refinement
   Layers name texts gone, the conventions manual and the other
   manuals, so they stay in the understanding text as the first
   refinement's case, and the next refinement sets its own from the
   tree. Weighed: a new list of today's tree, written ahead of the
   work (`knowledge/backbone-ideas/new-knowledge.md` §4, *Writing
   during the work*).
4. on the reviewer's word: the Instruction Text is an Agent Skill,
   `.claude/skills/refine-old-text/SKILL.md`, with its understanding
   text at `.claude/understanding/refine-old-text.md`. A refinement's
   moment is an action, the reviewer asking for one or a TODO item
   planning one, and an Agent Skill holds the instructions read when
   that work begins (`knowledge/backbone-ideas/agent-files.md` §7,
   *Agent Skills and Agent Rules*); no path marks it, so a Paths Rule
   does not fit. The name starts with a verb, as cover-new-work and
   read-copy-changes do, and says what the work does; by `git grep`
   no Agent Skill or text under `knowledge/` uses it. Weighed:
   `refinement`, a noun that does not say what is refined;
   `refine-the-repo`, true of the first refinement, though a later one
   may read less; `bring-text-to-new-rules`, plain but long.
Its stages:
1. the opening;
2. the part check: each part of the file to its home, the Instruction
   Text's form and name;
3. the understanding text and the Instruction Text, an agent commit;
4. the file gone, and its pointers: TODO, the glossary;
5. the followers: TODO's Backbone Idea item, the map's rows, the
   rewrite item's Ideas, the ADR;
6. the close.
Noticed for other ideas: none yet.
