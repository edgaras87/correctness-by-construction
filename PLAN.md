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

<!-- Copied into a Plan Step when it opens, and filled in. The Backend Kit's
     form, knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/records/plan/playbook.md, adapted to this
     repo (ADR-0057).
     Why the form is as it is: (records, knowledge/backbone-ideas/records.md
     §4, The plan; and records, in keeping knowledge,
     knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md §3). -->

**A Plan Step is the one piece of work being done now:** a TODO item big enough for a branch. It needs no Commit Plan when
each of its stages is one commit or a few: the stages already list the
commits. A stage that takes many commits opens a Commit Plan, under the
commit-plan Agent Skill. A small item needs no Plan Step, nor does a Kit Update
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
Plan Step enters a new one, not at every commit.** A Plan Step that knows how
its work is done lists its stages in its Notes: an Agent Skill's, those of a file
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
- [ ] How the Plan Step's work is done is known: the Agent Skills and Agent Rules it uses;
      a file in `.claude/approaches-on-trial/` that covers the work;
      or the stages its Notes list from earlier work. If none, the
      Plan Step covered it (`.claude/skills/cover-new-work/SKILL.md`).

**The Plan Step's own items,** written first, from the goal alone. Ask of
the goal: "how would I check that's true?" Each answer is one item:
a fact, checkable by looking, what and not how. Together they equal
the goal. For the goal of a Plan Step that births a Backend Repo, "the Backend Repo is born from
the Backend Kit at one Kit Version", one item is "its `.claude/kit-version.md` names
one Kit Version, ours, and nothing from another repo". What a stage uses sets the order of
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
      frame-the-system Agent Skill and in the build-the-next-slice Agent Skill.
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
      the ideas under `knowledge/`, the Backend Kit, the concept.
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

## Step: What a Backend Repo's reader gets in place of `concept/`  (the cover-new-work Agent Skill; the Foundation Check)    [x] 2026-12-04

Goal: what a Backend Repo's reader gets in place of `concept/` is decided on the reviewer's word, and the Backend Kit holds it, so the Plan Step on whether `concept/` stays can open.
Now: stage 4, close: every Plan Step Gate item ticked, main to take
the branch. Stages 1 to 3 are done.
Gate:

**At the opening.**

- [x] The Plan Step's branch `concept-reader-2026-12-04` is cut from main,
      and nothing of the Plan Step was done on main.
- [x] This Plan Step Gate was written before the work started.
- [x] How the Plan Step's work is done is known: no text covers deciding
      a Backend Repo's reader text, so the cover-new-work Agent Skill
      covers it; the Foundation Check runs on each text others stand on
      that changes; the stages below.

**The Plan Step's own items.**

- [x] An ADR records what a Backend Repo's reader gets: who the reader
      is, what the reader gets and when, and that `concept/` is not the
      public story. Each way not chosen is written with
      its reason.
- [x] The layers text says what was decided: its §3, the Backend Kit's
      item 5, and its §5, question 2, answered or narrowed to what stays
      open, with its trigger
      (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`).
- [x] The release Plan Step asks for the story of CBC design applied:
      its rule in records, in CBC backend design, its open question on
      where the story sits, and the playbook's Release step following it.
- [x] Each Idea moved here from the TODO item, and each added at the
      opening, is in a decision, in a text, or a TODO item.
- [x] The birth Plan Step's Notes say what this Plan Step changed for
      it, and that it waits for the Plan Step on whether `concept/`
      stays.
- [x] That Plan Step is a TODO item, holding the three Plan Step Gate
      items moved there from here on 2026-12-04, when decision 3 was
      narrowed.

**Known already,** from the cover-new-work Agent Skill's *Gates*, missed
by the items above:

- [x] No text here covered the work before the new one was written,
      or the gap was changed where it was.
- [x] Each new Adapted Understanding Text says what the work is for,
      the ways weighed, and what is not known yet.
- [x] Each change the work forced on the new texts is a commit of its
      own, its body saying what the work taught.

**At the close.**

- [x] Every link and path in the records resolves.
- [x] Every ADR a record cites exists.
- [x] Each pair of copies agrees, such as the worked example in the
      frame-the-system Agent Skill and in the build-the-next-slice Agent Skill.
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed.
- [x] New and changed text meets `.claude/rules/writing.md`.
- [x] Every commit on `concept-reader-2026-12-04` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*).
- [x] The Plan Step's lessons are written back where they came from:
      the ideas under `knowledge/`, the Backend Kit, the concept.
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*).

Notes: opened 2026-12-04, on the reviewer's word, from TODO's "Decide
what a Backend Repo's reader gets in place of `concept/`". It stops the
birth of `prepaid-balance`, which comes after it (devlog 2026-12-04,
the birth stops for the concept).

Stages:
1. **Read,** before anything is weighed: the five chapters of
   `concept/`; CBC design and CBC design in CBC backend design, the
   texts written from it; the layers text, §3's item 5 and §5's
   question 2; `TODO-CONVERSATION-MEMORY.md` §33; the 9 shipped lines
   that name `concept/`.
2. **Look for a home and choose the way:** the cover-new-work Agent
   Skill's Stages 0 and 1, each decision on the reviewer's word, one
   at a time. Among them: who the reader is; what the reader gets, its
   form and its layer; whether a Backend Repo may change it; what
   becomes of `concept/`.
3. **Write:** the ADR, the Release story's rule, and the layers text.
   The Foundation Check runs.
4. **Close,** and the birth Plan Step's Notes say it waits for the
   Plan Step on whether `concept/` stays.

Related TODO items, read at stage 2 for whether this Plan Step decides
them: "Decide whether the concept, the conventions and the ways of
working keep examples"; "Decide what becomes of releasing concept v2",
its trigger fired 2026-12-03; "Number the concept chapters' sections".
Each verdict, on the reviewer's word: "Number the concept chapters'
sections" goes, since the chapters stay unchanged and no reader
points into them; the next Plan Step reads it back from git at
`37bd7354^` if `concept/` stays (decision 3). "Decide whether the
concept, the conventions and the ways of working keep examples"
stays, its trigger and its lines as they stood before this Plan Step.
"Decide what becomes of releasing concept v2" stays unchanged: this
Plan Step does not decide it. The moved Idea "concept v2's release may
carry it" is declined: no Backend Repo pins a concept version, and its
reader is served by its own `README.md` (decision 2).
The moved Ideas, each settled: an understanding text with no
Instruction Text, and the layer 2 text shipped, by decision 2; whether
`docs/concept/` is what its readers want, and when a project holds
docs for them, by decisions 1 and 2; the chapters' Maintainer paths,
by one home, in CBC backend design, §3, which allows them. The Idea that the same description be the context an
Exploration Repo gets is declined, on the reviewer's word: there is no
such description now. explore-project-idea's open point stays as it is
(`.claude/understanding/change-knowledge/explore-project-idea.md` §7, *Open*, its first point).

Decisions:
1. **The reader is a person opening the Backend Repo** (2026-12-04,
   the reviewer), such as the reviewer later, a developer joining, or
   someone from the business. What the reader gets is decision 2's.
   The agent works by its Agent Skills, which carry the method, and
   does not need a text on CBC design to work: the Entry File's "Read
   `docs/concept/00-cbc.md` first" changes with it. Rejected: the
   agent first, people second, a full method text kept in step with
   CBC design and its backend case, which the Agent Skills already
   carry; two texts, a short one for people and a full one for the
   agent, the second a copy of what the Agent Skills hold.
2. **The reader gets the project's own story, read from its
   `README.md`, and no text on CBC design in general** (2026-12-04,
   the reviewer).
   `README.md` is true at every point, and grows as things become
   true. At birth it says what the repo is, and that its design comes
   first. After CBC Framing, its first paragraph states this system's
   Falsifiable Promise, as the delivered `README.md` already plans. At
   Release, a stranger can read from it how CBC design was applied
   here: the problem, what must never happen, and which Structural Wall
   keeps each System Guarantee, written from the records. Whether that
   story sits in `README.md` or in a doc of its own under `docs/` that
   `README.md` links to is open: it goes wherever `README.md` stays
   easier to read, decided at the first Backend Repo's Release (decision
   4). A story written before then
   would be a guess, rewritten at each finding, and a second copy of
   what `docs/system/`, the ADRs and the devlog hold. A text on CBC
   design in general is written when its trigger comes: a real reader
   needs CBC design explained, and the project's own records cannot
   serve them, such as a person joining a Backend Repo before its CBC
   Framing closes. Rejected:
   - a new short text on CBC design in general, in the Backend Kit's
     `reader-texts/`, landing at `docs/cbc-design.md` as a Kit Copy,
     taken and reversed the same day. No reader needs it now: the
     reviewer knows CBC design; the agent works by its Agent Skills;
     a developer reading the records finds each Defined Term in the
     Backend Kit's Defined Terms, and sees it on the project's own
     case. The agent's draft of it read best as a story of CBC design
     applied, which only the project can tell, at its end;
   - frame-the-system's one-page summary, `the-whole-system-in-plain.md`,
     written for the agent's work, its workflows and Defined Terms,
     the how before the why;
   - the two homes delivered as they are, which do not read alone and
     are kept for the Maintainer Repo's work;
   - `concept/` kept, trimmed, still outside the layers, a copy of CBC
     design that already drifted once, at its §7.
3. **`concept/` is not the public story, and stays delivered as it is
   until the next Plan Step decides it** (2026-12-04, the reviewer;
   narrowed the same day). Whether the agent, the reviewer or a
   developer needs it to understand how CBC design is applied is a
   question of its own: the next Plan Step reads the CBC design Agent
   Skills' understanding texts, how much the Backend Kit explains,
   and how layers 1 and 2 serve them, and decides `concept/` there.
   Its rows in `kit-files.md` and the lines that name it stay as they
   are. Rejected: no longer delivered, decided here, kept in the
   Maintainer Repo until a few Backend Repos finished (the decision as
   first taken, the same day): the reader question does not decide
   what the agent and developers need.
4. **The Release story is asked for by a rule in records, in CBC backend
   design, and the playbook's Release step follows it** (2026-12-04,
   the reviewer). The rule, beside the one on a clean machine: the
   release Plan Step's Plan Step Gate holds "a stranger can read, from
   the README, how CBC design was applied here: the problem, what must
   never happen, and which Structural Wall keeps each System Guarantee"
   (`knowledge/problem-domain-ideas/cbc-backend-design/records-in-cbc-backend-design.md` §5, *The other records*).
   The playbook's Release step adds the same item under *Known
   already*. It states the result, never the form or the place: where
   the story sits, in the README or in a doc of its own it links to,
   is the records text's open question 2, its trigger the first
   Backend Repo's Release. Rejected: the story fixed in the README now,
   or in a doc of its own now, before any story shows its length; the playbook line alone, a
   rule with no home above it; a TODO item here, at `prepaid-balance`'s
   Release, which its agent never reads.

From the TODO item, the reviewer's of 2026-11-08, narrowed 2026-11-30, moved here at the opening, its lines as they stood, and two Ideas added at the opening, dated:

Context: the concept itself is split, into CBC design and its
backend case, and the five CBC Agent Skills are moved into
layer 3, each standing on the backend case (2026-11-29 and
2026-11-30, their Plan Steps). `concept/` stays shipped, kept as
the two texts were written from it, and changes only when a term
it uses changes in them (2026-12-01, the reviewer): the birth
copies it to `docs/concept/`, and 43 lines in 13 shipped files
name it, by `git grep` on 2026-11-30. A Backend Repo meets it
first, and its run judges how CBC design is told to its
readers. Whether it is retired is decided here
(`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`
§3, *The layers*, the Backend Kit's item 5). No fact or step of
the methods may be lost.
Ideas:
- what takes its place may be the case the layers leave open:
  an understanding text with no Instruction Text, such as the
  description of CBC system design for a Backend Repo's readers
  (the stack Plan Step, decision 6);
- it may be the same text as CBC design, in CBC backend design,
  the layer 2 Problem Domain Idea, shipped to the reader
  (2026-12-01, the reviewer);
- concept v2's release may carry it, since every CBC Run pins a
  concept version;
- the same description may be the context an Exploration Repo
  gets delivered, when its project idea is to be built by CBC
  design, so exploring can run there in isolation (2026-11-30,
  the reviewer;
  `.claude/understanding/change-knowledge/explore-project-idea.md` §7, *Open*,
  its first point).
Trigger: the first Backend Repo's run shows how its readers take
`docs/concept/`. The layers' question 2, what the Backend Kit
holds, is answered from it
(`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`
§5, *Open questions*) (2026-12-01, the reviewer).
See: devlog 2026-11-08, CBC design beyond backends; devlog
2026-11-29, the concept split; `TODO-CONVERSATION-MEMORY.md`
§33, *CBC design beyond backends*.
More Ideas, added at the opening:
- whether `docs/concept/` is what we want as a doc for its readers; when a
  project holds docs for readers other than its developers and its
  agent, from the start or at a Release; and how to place one whose
  form is not known yet (2026-12-04, the reviewer).
- each of the five chapters opens with a comment naming Maintainer Repo
  paths, `knowledge/backbone-ideas/cbc-design.md` and its backend case,
  which a Backend Repo cannot open. One home allows such a path, as a
  note for the Maintainer Repo, when the text says all its reader needs
  on its own (`knowledge/problem-domain-ideas/cbc-backend-design/one-home-in-cbc-backend-design.md`
  §3, *What a Backend Repo may cite*). 88 lines in 20 Backend Kit
  files name one, by `git grep` on 2026-12-04 (2026-12-04, the birth's
  first run; corrected the same day).

---

## Step: The birth of `prepaid-balance`  (the cover-new-work Agent Skill; the Foundation Check)    [!] stopped: the Plan Step on whether `concept/` stays (devlog 2026-12-04, the birth stops for the concept; devlog 2026-12-04, the concept step closes)

Goal: `prepaid-balance` is a Backend Repo, born from the Backend Kit at one Kit Version by a birth Agent Skill of our own, which takes the place of `delivery/installs/pure-seed.md`.
Now: stage 3, write and birth: the Agent Skill's Stage 4, fill 1, next. Stages 1, 1b and 2 are done.
Gate:

**At the opening.**

- [ ] The Plan Step's branch `birth-2026-12-03` is cut from main,
      and nothing of the Plan Step was done on main.
- [ ] This Plan Step Gate was written before the work started.
- [ ] How the Plan Step's work is done is known: no text covers a birth by
      an Agent Skill, so the cover-new-work Agent Skill covers it; the
      Foundation Check runs on each text others stand on that changes;
      the stages below.

**The Plan Step's own items.**

- [ ] `prepaid-balance` holds the Backend Kit's files at one Kit Version,
      all that decision 1 says it takes, and its `.claude/kit-version.md`
      names that Kit Version, ours, and the path of each Kit Copy delivered.
- [ ] Nothing in `prepaid-balance` comes from a repo other than this one.
      No record's form holds an entry of ours, and no Kit Copy carries
      a *Decisions* footer.
- [ ] `prepaid-balance`'s history before the birth stands unchanged: the
      Hygiene Base and `BRIEF.md`.
- [ ] The Repo Register holds `prepaid-balance`'s row as a Backend Repo,
      its *settled snapshot* the birth's start commit.
- [ ] A birth Agent Skill of our own is in `.claude/skills/`, with its
      Adapted Understanding Text in `.claude/understanding/`, written from
      the two *A birth* sections of Change knowledge, and this birth was made by it.
- [ ] `delivery/installs/pure-seed.md` is gone. No Living Text points at
      it, except by design. ADR-0016's birth procedure of record has
      moved, by an ADR. Auto-run's stage 6 names the birth Agent Skill.
- [ ] Each Adapted Understanding Text the birth delivered sits in a
      subject folder under `.claude/understanding/`, none at its top,
      by decision 5 (added with it).
- [ ] Each Idea moved here from the TODO item, below, is in a decision,
      in a text, or a TODO item.

**Known already,** from the cover-new-work Agent Skill's *Gates*, missed
by the items above:

- [ ] The reviewer chose the birth Agent Skill's way, and each way not
      chosen is written with its reason.
- [ ] The Adapted Understanding Text says what the work is for, the ways
      weighed, and what is not known yet.
- [ ] Each change the work forced on the new texts is a commit of its own,
      its body saying what the work taught.

**At the close.**

- [ ] Every link and path in the records resolves.
- [ ] Every ADR a record cites exists.
- [ ] Each pair of copies agrees, such as the worked example in the
      frame-the-system Agent Skill and in the build-the-next-slice Agent Skill.
- [ ] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed.
- [ ] New and changed text meets `.claude/rules/writing.md`.
- [ ] Every commit on `birth-2026-12-03` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*).
- [ ] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*).
- [ ] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*).
- [ ] The Plan Step's lessons are written back where they came from:
      the ideas under `knowledge/`, the Backend Kit, the concept.
- [ ] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*).

Notes: opened 2026-12-03, on the reviewer's word, from TODO's "Write the
birth Agent Skill while the first Backend Repo is born"; its trigger fired
at the rewrite's close. `prepaid-balance` is worked by hand (devlog
2026-12-03, evening).
Stopped 2026-12-04 for the Plan Step on what a Backend Repo's reader
gets in place of `concept/`, which closed with ADR-0101: the reader
gets the project's own story, and `concept/` stays delivered as it is.
Nothing it changed reaches this Plan Step's stages yet. It waits now
for the Plan Step on whether `concept/` stays (`TODO.md`, first under
*Next*). When that closes, this branch is fast-forwarded to main;
stage 3 runs again from the Agent Skill's Stage 2 at a new Kit
Version, and whether `birth` in `prepaid-balance` is cut again is
decided then. The birth Agent Skill's first subject, "records and
concept", changes if `concept/` leaves.

Stages, from the cover-new-work Agent Skill and the TODO item:
1. **Decide,** each on the reviewer's word, one at a time:
   - whether the birth delivers the whole Backend Kit or a part. First;
   - a birth branch in `prepaid-balance`, or the start straight on main;
   - where the Repo Register lives;
   - how the birth meets a repo that already exists.
1b. **Group the understanding texts:** decision 5's work, in the
   Backend Kit, before stage 3. The Foundation Check runs.
2. **Look for a home and choose the way:** the cover-new-work Agent
   Skill's Stages 0 and 1. Input: the two *A birth* sections,
   `pure-seed.md`'s steps, and the birth approaches CBC Runs 5 and 6
   put on trial. `pure-seed.md`'s known faults, listed in the Ideas
   below, are fixed in the Agent Skill, not copied.
3. **Write and birth:** its Stage 2. The birth Agent Skill and its
   Adapted Understanding Text are written while it runs on
   `prepaid-balance`. Each commit in `prepaid-balance` is on the
   reviewer's word.
4. **Register:** the Repo Register takes `prepaid-balance`'s row.
5. **Retire `pure-seed.md`:** the ADR, the pointers, and auto-run's
   stage 6. The Foundation Check runs.
6. **Close.**

Out of scope: `prepaid-balance`'s own Step 0, which its agent works
after the birth (`knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §4, *A birth*).

Decisions:
1. **The birth delivers the whole Backend Kit, the stack's three Agent
   Skills included** (2026-12-03, the reviewer, as on 2026-12-01).
   `BRIEF.md` names no stack: its line 81 asks for "a place to run it,
   and a database", and CBC Framing chooses the stack. Each stack Agent
   Skill refuses to start before its inputs exist
   (`knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §4, *A birth*).
   One not used gets the line "we do not use this" (2026-12-01, the
   reviewer).
   Rejected: a part of the Backend Kit. Its trigger is the first project
   that wants a part, and `prepaid-balance` does not. Its two questions
   stay open
   (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §4, *A birth*, its *Open*).
2. **The birth works on a branch in `prepaid-balance`, and main takes
   it by fast-forward** (2026-12-03, the reviewer; changed 2026-12-04,
   the reviewer, at stage 3). A branch, `birth`, cut from main above the
   brief, holds in order: the delivery as it arrived, in two commits,
   `.claude/` apart from the rest, nothing changed; the check, run on
   them; each fill, a commit of its own; `.claude/kit-version.md`. Main
   moves to its tip by fast-forward, on the reviewer's word, every
   commit kept. That tip is the start, the first *settled snapshot*:
   every Kit Copy still as it arrived, and `.claude/kit-version.md`
   beside them. Step 0 then opens as its playbook says: its branch cut
   from main after the start, every commit on it Step 0's own
   (`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/records/plan/playbook.md`, *The Plan Step Form*, its *At the opening*).
   Rejected:
   - the start straight on main, the delivery and its fills in the
     same two commits (2026-12-03). No commit showed the delivery as it
     arrived, and the check had to allow the filled lines;
   - main taking the branch squashed into one commit or a few, as main
     took the brief
     (`.claude/understanding/change-knowledge/explore-project-idea.md` §3, *The exploring branch*).
     The commits as arrived would live only on a local branch, and the
     birth's few commits hold nothing to clean;
   - a birth branch holding the start, with Step 0 worked above it and
     main fast-forwarded at Step 0's close. Step 0's branch would hold
     a commit made before Step 0 opened; this branch ends before Step 0.
3. **The Repo Register is `ARCHITECTURE.md` §2.5's table of repos**
   (2026-12-03, the reviewer). The table gains two columns: each
   row's kind, CBC Run, Exploration Repo or Backend Repo, in place of
   the note under the table; and its *settled snapshot*, "—" for a row
   that is not a Backend Repo. Its Backend Repo rows are the Repo
   Register. At a birth the row stays, and its kind changes; the name
   stays too. Rejected: a table of its own, holding only Backend
   Repos, which the Repo Register's definition names
   (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms*).
   Each row would move at its birth, and one set of repos would sit
   in two lists.
4. **The birth meets a repo that already exists** (2026-12-03, the
   reviewer). `prepaid-balance`'s main holds the Hygiene Base and
   `BRIEF.md`, its worktree clean, and its three hygiene files match
   the Backend Kit's, by `diff`. So:
   - no new repo and no hygiene commit: `pure-seed.md`'s step 3 is
     skipped;
   - the delivery's branch is cut from main, above the brief, by
     decision 2;
   - `BRIEF.md` and `exploring` are not touched;
   - the birth Agent Skill is written for this case only, a repo grown
     from an Exploration Repo. A birth into a new, empty folder is not
     written now. Its trigger: the first birth with no Exploration
     Repo before it.
5. **A Backend Repo's understanding texts land in subject folders,
   one level, as ours do** (2026-12-03, the reviewer). Each
   Adapted Understanding Text the Backend Kit delivers lands in
   `.claude/understanding/<folder>/<name>.md`, none at the top:
   `cbc-system-design/` 5, `change-knowledge/` 3, `looking-back/` 2,
   `ways-of-working/` 7, `tool-binding/` 1. The CBC design group is a
   folder of its own; keeping knowledge's subject folders stand
   beside it. A Backend Repo's own new understanding text goes in a
   folder the same way. Before the birth, since it changes what the
   birth delivers: 18 landing paths in `kit-files.md`, the
   change-a-kit-copy and cover-new-work Adapted Cases, which say
   `.claude/understanding/<name>.md`, and 8 pointers in Backend Kit
   texts. Rejected: the Backend Kit's whole tree mirrored, its
   `keeping-knowledge/` level holding one entry; the flat folder,
   unlike ours.
6. **What the birth Agent Skill does** (2026-12-04, the agent's draft,
   kept on the reviewer's word; stage 2, the cover-new-work Agent
   Skill's Stage 1, step 1). It gives an Exploration Repo the whole
   Backend Kit at one Kit Version. The files reach the repo's main
   above the brief, by fast-forward (decision 2, changed 2026-12-04), with agent files and project files in
   separate commits. The delivery is checked against
   `knowledge/adapted-cases/cbc-backend-design/kit-files.md`. Then the
   Repo Register row is written, and the prompt for the first session
   is ready. It decides nothing that needs judgment.
7. **The check of the delivery is a stage of the birth Agent Skill**
   (2026-12-04, the reviewer). The delivery copies by the rows of
   `kit-files.md`. The check trusts nothing copied: it compares each
   landed file with the Backend Kit at the Kit Version's commit, read
   from git, so a file the delivery missed shows as missing. Rejected:
   a second Agent Skill that checks, apart from the one that delivers
   (`temp/common-ground/between-repos-simulation.md` §5.1, step 2). It
   guards against a mistake in the delivering steps, but would read
   the same list, a second text with no source of its own. Its
   trigger: the first birth whose check passes a file later found
   wrong. The deliver-the-kit-update Adapted Understanding Text's "as
   at birth", §4 and §7, changes with the birth Agent Skill's commit.
8. **The birth Agent Skill is numbered steps the agent works with its
   own tools** (2026-12-04, the reviewer), as the deliver-the-kit-update
   Agent Skill is. A step names no file path: it copies by
   `kit-files.md`'s rows. A shell line stands only where the exact
   command matters, such as `git show` of a file at a commit. No
   Backend Kit file carries a *Decisions* footer, so every file is
   copied byte for byte, and `pure-seed.md`'s footer strip goes.
   Rejected: shell blocks to paste, as `pure-seed.md` has, whose
   hand-written paths broke at ADR-0096, and code in a repo of
   documents only; a script file in the Agent Skill's folder, a new
   kind of file nothing yet needs.
9. **The first session's prompt is kept in the birth Agent Skill**
   (2026-12-04, the reviewer), the same for every birth, and given in
   that session. It says only what is true of the session; what Step 0
   must reach is the playbook's, which is delivered. It is written new
   in stage 3: `pure-seed.md`'s prompt speaks of a branch never merged,
   a problem that arrives later, and a CBC Run. Rejected: a Backend Kit
   file, delivered (`temp/common-ground/between-repos-simulation.md`
   §5.1, step 3), so the Backend Repo could change it and offer the
   change back; a file and a row for a text used once per repo. Its
   trigger: the first birth whose prompt needed a change the Backend
   Repo before it found.
10. **The Backend Kit's `README.md` and Entry File are fixed before
    stage 3** (2026-12-04, the reviewer). They said the problem arrives
    later with the Project Brief, and `prepaid-balance` holds
    `BRIEF.md` on main before its birth. They now say the Project
    Brief, `BRIEF.md`, names the problem, as the Backend Kit's Defined
    Term already did. Rejected: delivering them as they were, for the
    Backend Repo's agent to fix in Step 0: text known false, and a
    judgment left to the agent.

From the TODO item, the reviewer's of 2026-09-26, moved here at the opening, its lines as they stood, and one Idea added since, dated:

Context: Change knowledge holds birth's idea, and no Adapted Case runs it:
for any Backend Repo, Change knowledge, in keeping knowledge
(`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §4, *A birth*); what the Backend Kit adds, Change knowledge, in CBC backend design
(`knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §4, *A birth*). `delivery/installs/pure-seed.md` holds
only the steps that birth a CBC Run, and stays until this item
(the exchange manual's Plan Step, 2026-11-29, decision B; the
Pure Seed Plan Step, 2026-12-02). The Agent Skill is written from
those two sections, and takes `pure-seed.md`'s steps, never its
idea. Then `pure-seed.md` goes, and ADR-0016's procedure of
record moves. The first Backend Repo to be born is `prepaid-balance`, at `~/IdeaProjects/prepaid-balance`, its brief on main (`ARCHITECTURE.md` §2.5).
Ideas:
- first-time work on our side, so covered by the cover-new-work
  Agent Skill (ADR-0092).
- the birth starts by choosing the kit from the brief's kind
  of project; with one kit, it checks the kit fits. No text
  says how yet (2026-12-01, the reviewer).
- the whole Backend Kit goes to `prepaid-balance`, the stack
  included. The brief names no stack, and framing still chooses
  it; a stack Agent Skill not used gets the line "we do not use
  this" (2026-12-01, the reviewer).
- a birth that delivers part of the Backend Kit: an open point
  of Change knowledge, in keeping knowledge, with its trigger
  (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §4, *A birth*, its *Open*) (2026-12-02, the reviewer; moved there by
  the Pure Seed Plan Step).
- a birth branch, cut from main, which holds the brief. The
  Backend Kit Copies are committed there as they arrived: the
  start. The Backend Repo's Step 0 works above it, fills the
  Record Stubs, and main moves to the branch's tip by
  fast-forward at Step 0's close, with no cleanup. So main moves
  only at a gate's close, and the start's commit, the first
  *settled snapshot*, stays on main unchanged (Change knowledge, in
  keeping knowledge,
  `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md`
  §3.2, *Read Copy Changes*). Weighed against the start straight
  on main, which moves main at no gate. Not decided (2026-12-01,
  the agent).
- where the Repo Register lives: Change knowledge, in keeping knowledge
  defines it, and no file holds it yet (§1 there). The birth
  writes the Backend Repo's row in it (§3.2 there). The first
  choice weighed: the same table, `ARCHITECTURE.md` §2.5, the
  Exploration Repo's row taking the *settled snapshot*. Another,
  the reviewer's: a column naming each row's kind, CBC Run,
  Exploration Repo or Backend Repo, in place of the note under
  the table (`4b35e3c4`). The kind changes at the birth, from
  Exploration Repo to Backend Repo, and the name stays.
- how the birth meets a repo that already exists: `pure-seed.md`
  makes a new repo and its hygiene commit. An Exploration Repo's
  main starts at the Hygiene Base too (`8b21e240`), and holds the
  brief above it, where a new repo's main holds nothing more. So `pure-seed.md`'s step 3 is skipped.
- `pure-seed.md`'s prompt speaks of a branch holding the delivery as
  it arrived, never merged, and says the problem arrives later; at this birth the brief is
  already on main.
- `pure-seed.md`'s body and start prompt call the new repo a CBC
  Run, and its maker "the Concept Deliverer"; the Agent Skill says
  Backend Repo and Maintainer Repo (2026-12-03, the repo-wide
  check).
- the Backend Kit's Entry File and README stub say the same:
  "The problem arrives with the Project Brief", "The problem is
  not yet chosen". A Backend Repo born from an Exploration Repo
  holds `BRIEF.md` on main from its birth (2026-12-02, the
  Backend Kit's words Plan Step).
- `pure-seed.md`'s step 2 strips footers under `.claude/shapes`,
  which no step has made by then: the Output Shapes land in step
  4. Under `bash -e` step 2 stops there; pasted by hand it runs
  through (devlog 2026-11-30, night; noticed again 2026-12-01,
  the Output Shapes Plan Step). Since the waiting files' Plan
  Step the container holds no `.claude/skills` or `.claude/rules`
  either (2026-12-02).
- `pure-seed.md`'s step 6 check says the second seed commit holds
  "the method and stack Agent Skills with the method's Output
  Shapes and their Glossary Names": the shapes-lifecycle Agent
  Rule, the retrospective pair and the visual-comparison Agent
  Skill are left out (2026-12-01, the visual-comparison Agent
  Skill's Plan Step), and the one-home and writing Agent Rules
  and the commit-plan and commit-messages Agent Skills, which
  left the first seed commit for the second (2026-12-01, their
  Plan Steps). Change knowledge's two Adapted Cases, the Defined Terms and
  `.claude/kit-version.md` have a check item of their own
  (2026-12-02, the waiting files' Plan Step).
- `pure-seed.md` copies the keeping-knowledge cases from
  `$keeping_dir/<case>`, at the group's top. Since ADR-0096 each
  sits in a subject folder, so those copies fail (2026-12-03, the
  Commit Set for Change knowledge, commit 4).
- a check that names a seed commit by its order is compared
  with the whole run's `git log`, not only its files: step 6
  named the second seed commit for the third from `76ada18c`,
  and that Plan Step's whole run passed (2026-12-02, the Kit
  Copy list's Plan Step, stage 5).
- the birth Approach on Trial that CBC Runs 5 and 6 offered is
  read as input when the Agent Skill is written: CBC Run 6's
  `.claude/approaches-on-trial/birth.md`, 83 lines, one use, and
  CBC Run 5's (`temp/reading-run-6-2026-11-26.md`, FINDING-2;
  `temp/reading-run-5-2026-11-26.md`, FINDING-10). Held, not
  judged, until now (ADR-0089; 2026-12-03, the rewrite's close
  Plan Step, decision 7).
Trigger: TODO's "Rewrite today's Maintainer Repo into the layers
model, by the map" closed, the waiting files' item with it: the
birth delivers the Backend Kit as the layers model has it
(2026-12-01, the reviewer). Its words were decided and applied
first (2026-12-02, the Backend Kit's words Plan Step). Fired 2026-12-03, at the rewrite's close.
See: devlog 2026-09-26, evening; and 2026-09-30, night,
later, where `pure-seed.md` was brought up to date for it;
devlog 2026-12-01, the close of "The first Exploration Repo,
from project idea to birth", where stage 5 was re-cut.
