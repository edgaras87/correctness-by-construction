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

## Step: Tell a Kit Copy by a list of the Backend Kit's files, not by headers  (the commit-messages Agent Skill)    [~]

Goal: a Kit Copy is told by a list, never by its header. Our list
names every Backend Kit file, where it lands in a Backend Repo, and
whether it is a Kit Copy; a Backend Repo's `.claude/kit-version.md`
lists its Kit Copies, written at birth and at each Update Take; no
Backend Kit file names itself one.
Now: stage 8, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `kit-files-2026-12-02`, if it has one,
      is cut from main, and nothing of the Plan Step was done on main. (2026-12-02, cut at `163ad1a2`, before the opening commit)
- [x] This Plan Step Gate was written before the work started. (2026-12-02, in the Plan Step's opening commit, `93a0bef9`)
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the waiting files' Plan Step. (2026-12-02)

**The Plan Step's own items.**

- [x] `knowledge/adapted-cases/cbc-backend-design/kit-files.md` has
      one row for every file under
      `knowledge/adapted-cases/cbc-backend-design/` but itself, and for
      every file shipped from `delivery/` and `concept/`, the playbook's
      Plan Steps one row: its path here, its path in a Backend Repo,
      and whether it is a Kit Copy or the Backend Repo's own from
      birth. None missed and none extra, by script against
      `git ls-files`. Its header comment says what the list is for
      (decisions 1 and 4). (2026-12-02, `b612dd08`; by script, 86 rows, none missed or extra against `git ls-files`)
- [x] No file under `knowledge/adapted-cases/` says it is one of the
      Backend Kit's files, by `git grep -i`. The 15 Instruction Texts
      carry no header comment; each of the other 22 headers changed
      only in those words (decisions 2 and 8). (2026-12-02, `07e34211`; by `git grep -il`, none)
- [x] change-a-kit-copy's rule 3 says where a Kit Copy's Adapted
      Understanding Text sits, by its name. Its understanding text
      says why the name, and not a pointer in each Instruction Text
      (decision 8; added at stage 3). (2026-12-02, `07e34211` and `2921ed4f`)
- [x] change-a-kit-copy's `rule.md` says a Kit Copy is a file
      `.claude/kit-version.md` lists. Change, in CBC backend design §2
      says why a list tells a Kit Copy, the header weighed and
      rejected; change-a-kit-copy's understanding text keeps only its
      own reason, and points there (decisions 3, 4 and 9). (2026-12-02, `2921ed4f`)
- [x] The read-copy-changes Agent Skill's Stage 3 compares the Kit
      Copies `.claude/kit-version.md` lists, and each new file in a
      listed Agent Skill's folder. Change, in keeping knowledge §3.2
      says why (decision 10; added at stage 4). (2026-12-02, `2921ed4f` and `f8ae852e`)
- [x] Change, in keeping knowledge §3.6, item 4, and
      take-the-kit-update's item 4 give `.claude/kit-version.md` three
      parts: the Kit Version, the *version snapshot*, and the Kit
      Copies' paths in the Backend Repo. At birth it holds the Kit
      Version and the paths (decision 3). (2026-12-02, `2921ed4f`)
- [x] Change, in keeping knowledge §3.5, under *Open*, holds the case
      of a file the Backend Repo owns from birth, added to the Backend
      Kit, or its form changed, after a Backend Repo's birth, with
      that trigger (decision 3, its open point). (2026-12-02, `2921ed4f`)
- [x] `delivery/installs/pure-seed.md` writes `.claude/kit-version.md`
      with the Kit Version and the path of every Kit Copy it lands.
      Run whole into a scratch folder, the paths listed equal the Kit
      Copies landed, by script against `kit-files.md` (decision 3). (2026-12-02, `f83754f2`; run whole into a scratch folder: 68 paths, the same set as `kit-files.md`'s Kit Copy rows, each identical to its source, footer stripped)
- [x] The deliver-the-kit-update Agent Skill gives each file of a Kit
      Update its path in the Backend Repo from `kit-files.md`. Its
      understanding text holds no open point on where each file lands. (2026-12-02, `f8ae852e`)
- [x] change-a-kit-copy's `paths:` are unchanged (decision 5). (2026-12-02, by `git diff`)
- [x] The layers of knowledge, in keeping knowledge, Change, in CBC
      backend design, and `ARCHITECTURE.md` say nothing this Plan Step
      makes untrue. (2026-12-02, read; the layers text's §3.5 and ARCHITECTURE's §2 followed, `ab96040e`)
- [x] Nothing tells a Kit Copy but the list: read whole, Change, in
      keeping knowledge §3.1, §3.2, §3.5 and §3.6, and Change, in CBC
      backend design; read at the lines a search for Kit Copies finds,
      the understanding texts of read-copy-changes, judge-copy-changes
      and deliver-the-kit-update (added at stage 4). (2026-12-02, read at stage 7; nothing found)
- [x] `CHANGELOG.md` is unchanged, and no ADR is written (decision 4). (2026-12-02, by `git diff`)

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves. (2026-12-02, by script: every miss is a path in a Backend Repo, a folder fragment, or the weighed `.claude/kit-copies.md`)
- [x] Every ADR a record cites exists. (2026-12-02, by script over the added lines: none missing)
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill. (2026-12-02, by `cmp` and `diff`: the worked examples, and the approach-drafting Approach on Trial with the container's)
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed. (2026-12-02, by `grep` of the lines added: only the Now label, this item and dated decisions)
- [x] New and changed text meets `.claude/rules/writing.md`. (2026-12-02)
- [x] Every commit on `kit-files-2026-12-02` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*). (2026-12-02, by script: 9 subjects from `163ad1a2` exclusive to `31bd981d`, longest 63, none past 70)
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*). (2026-12-02, by script over the same 9)
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*). (2026-12-02: each is placed, as the Notes say)
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept. (2026-12-02, on the reviewer's word: two Ideas on TODO's rewrite item and one on the birth item)
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*). (2026-12-02: unchanged, each line passes)
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*). (2026-12-02: none drafted or used)

Notes: opened 2026-12-02. It is TODO's "Tell a Kit Copy by a list of
the Backend Kit's files, not by headers", whole, which left TODO at
this opening; its words are in git at `163ad1a2:TODO.md`. Its why:
a header is a message to the agent in a file people read (the
waiting files' Plan Step, decision 3, in git at `1706dc30:PLAN.md`).
Decisions, each on the reviewer's word, before the opening:
1. the list sits at `knowledge/adapted-cases/cbc-backend-design/kit-files.md`,
   beside `defined-terms/`, and is never shipped. A row for each
   file: its path here, its path in a Backend Repo, a Kit Copy or
   the Backend Repo's own from birth. It is the one home of which
   files are the Backend Kit's, so Deliver the Kit Update compares
   those. Weighed: the Pure Seed's copy lines, which go with the
   Pure Seed; layer 2, which never lists the files below it;
2. the words "one of the Backend Kit's files" leave the 37 headers,
   nothing else in them: 17 understanding texts, 15 Instruction
   Texts, 4 Output Shapes and the Defined Terms. With the list they
   would be a second home. Weighed: kept as a hint for a reader.
   Decision 8 took the 15 Instruction Texts' headers whole;
3. `.claude/kit-version.md` holds three parts: `Kit Version:`,
   `Version snapshot:`, and under `Kit Copies:` each Kit Copy's path
   in the Backend Repo. A file not listed is the Backend Repo's own.
   Birth writes the first and the paths, from `kit-files.md`; each
   Update Take rewrites it whole, the paths those the Kit Update
   gave. Weighed: a separate `.claude/kit-copies.md`, two files for
   one state, rewritten in the same commit.
   Its open point: a file the Backend Repo owns from birth, such as a
   new Record Stub, never reaches a Backend Repo already born, since
   a Kit Update carries only Kit Copies; nor does a Record Stub's
   changed form. It goes in Change, in keeping knowledge §3.5, under
   *Open*, its trigger: the first file of the Backend Repo's own from
   birth, added to the Backend Kit, or its form changed, after a
   Backend Repo's birth;
4. no ADR: the why sits where the reader of the rule reads it,
   change-a-kit-copy's understanding text §2, and `kit-files.md`'s
   header; no ADR is turned. No `CHANGELOG.md` entry
   (`CHANGELOG.md`, its header comment; ADR-0039);
5. change-a-kit-copy's `paths:` stay. The 11 shipped files that land
   outside them are all waiting for their moves; each move checks its
   landing path, an Idea on TODO's rewrite item (`163ad1a2`).
   Weighed: the paths widened now, lines their moves change again.
Decisions, each on the reviewer's word, during the work:
6. at stage 2: of the files shipped from `delivery/` and `concept/`,
   9 are Kit Copies: the three glossaries, the approach-drafting
   Approach on Trial and the 5 concept chapters. The container's
   `PLAN.md`, a Record Stub, the glossary index and the playbook's
   Plan Steps, filled into `PLAN.md`, are the Backend Repo's own: it
   ticks and changes them as a record;
7. at stage 2: the Pure Seed ships 5 files under
   `knowledge/adapted-cases/` nowhere. The Tool Binding and repo
   hygiene's understanding text are Kit Copies, landing in
   `.claude/understanding/`; the Pure Seed gains a copy line for each
   at stage 5. The 3 files of the Stack Overlay for Java and Spring
   are a third kind, not shipped, waiting on TODO's "Decide whether
   the cbc-bootstrap Agent Skill points at the Spring Stack Overlay,
   or 'grow, never overwrite' stands". Weighed: all 5 not shipped,
   which would say the Backend Kit's own Tool Binding is not in it;
8. at stage 3, on the reviewer's question whether the Instruction
   Texts need their header comment at all: the 15 go whole, the two
   notes "No paths: line, so it loads in every session" with them.
   Each only pointed at its Adapted Understanding Text, read every
   time the Instruction Text loads and needed only when it changes.
   The Entry File's test 2, *No moment*, says why, by its own reason
   (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File
   is written*). change-a-kit-copy, which loads at that moment, says where the
   Adapted Understanding Text sits instead: `.claude/understanding/`,
   named after its Agent Skill or Agent Rule, an Output Shape's
   shapes-lifecycle's. No idea text asked for the pointer. The
   17 understanding texts', the 4 Output Shapes' and the Defined
   Terms' headers stay: each is read at its own moment, or holds more
   than a pointer. Weighed: the comments removed in a later Plan
   Step, the same 15 lines changed twice;
9. at stage 4: the why of the list sits at layer 2, each side in its
   Change text. Change, in CBC backend design §2, *Which file is a
   Kit Copy*, the Backend Repo's: a file is a Kit Copy when the list
   names it, the header weighed. Change, in keeping knowledge §3.6,
   item 4, the Maintainer Repo's: the three parts, and Read Copy
   Changes finds the Kit Copies there. change-a-kit-copy's
   understanding text keeps only its own reasons: why it loads for
   both kinds of file, and why a name finds the why (decision 8).
   It turns decision 4's home of the why: change-a-kit-copy,
   take-the-kit-update and read-copy-changes all rely on it.
   Weighed: the why whole in change-a-kit-copy's §2, out of reach of
   take-the-kit-update, which writes the list;
10. at stage 4: read-copy-changes' Stage 3 told a Kit Copy by "the
    Backend Kit's folders, new files among them", a third way, its
    why written nowhere since its first commit, `c282f892`. It
    compares the Kit Copies the list names, and each new file in a
    listed Agent Skill's folder, which changes that Adapted Case. Any
    other new file is the Backend Repo's own, never a Copy Change
    (Change, in keeping knowledge §3.7). The why goes in §3.2,
    *What is compared*; the Agent Skill changes at stage 6, an agent
    commit. Weighed: the list alone, which misses a reference added
    to a Kit Copy's Agent Skill. On the reviewer's question whether
    the change simulation is checked again: no, it is input, never
    rules, and never chose the header; the lighter read of Change
    joined the gate instead, over a TODO item before the birth.
Before the opening, on main, on the reviewer's word: a birth that
delivers part of the Backend Kit, an Idea on TODO's birth item
(`163ad1a2`). Not now: the whole Backend Kit goes to
`prepaid-balance` (2026-12-01).
Found at the opening:
- 74 files under `knowledge/adapted-cases/`, by `git ls-files`: 37
  say they are one of the Backend Kit's files, by `git grep -il`, each
  in its header, and change-a-kit-copy's `rule.md` in its rule line
  too; 37 do not;
- 11 files shipped from `delivery/` and `concept/`, by
  `git ls-files`: the approach-drafting Approach on Trial, the
  container's `PLAN.md`, the glossary index, three glossaries, and 5
  concept chapters; and the playbook's Plan Steps, filled into
  `PLAN.md`. All land outside change-a-kit-copy's `paths:`;
- no Problem Domain Idea names the header, by `git grep -i header`;
- 1 line points at change-a-kit-copy's understanding text §2 by its
  title, the TODO item's own, which leaves with it;
- 3 lines name the TODO item: TODO's birth item, its Idea and its
  Trigger, which point at this Plan Step from the opening; and
  deliver-the-kit-update's open point, which goes at stage 6, an
  agent commit.
Stages:
1. the opening;
2. `kit-files.md` (decision 1);
3. the 37 headers, and change-a-kit-copy's rule 3 (decisions 2
   and 8);
4. Change's texts: Change, in keeping knowledge §3.5 and §3.6;
   change-a-kit-copy; take-the-kit-update (decisions 3 and 4);
5. the Pure Seed, run whole (decision 3);
6. deliver-the-kit-update and read-copy-changes, an agent commit;
7. the followers: the layers text, Change, in CBC backend design,
   `ARCHITECTURE.md`, TODO;
8. the close.
Noticed for other ideas:
- our own Agent Skills and Agent Rules in `.claude/` point at their
  understanding text in a line of their body, as the Backend Kit's
  15 did in a comment (decision 8). Whether ours need it is our
  layer 4's question; placed in TODO's "Decide whether our own
  Agent Skills and Agent Rules keep their line pointing at their
  understanding text", under *Later* (`31bd981d`).
- 5 understanding texts' headers still say "Why it carries no
  Foundation Line", by `git grep -l`, though the Foundation Line
  went with the waiting files' Plan Step. Placed: the line deleted
  from all 5, on the reviewer's word (`a7f1b4b0`).
