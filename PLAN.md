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

## Step: The Backend Kit's glossaries become Defined Terms  (the commit-messages Agent Skill)    [~]

Goal: the Backend Kit holds no glossary. A Backend Repo finds the
Backend Kit's words in the Backend Kit's terms text, and writes the
words it coins as Defined Terms in a terms text of its own. The three
delivered glossaries and the glossary's Record Stub are gone, and no
line of Living Text points at them.
Now: stage 8, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `glossaries-2026-12-02`, if it has one,
      is cut from main, and nothing of the Plan Step was done on main
      (2026-12-02, cut at `fdf758a9`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-02, in the opening commit, `00763c74`).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the New knowledge Plan Step (2026-12-02).

**The Plan Step's own items.**

- [x] By script, each Name the three delivered glossaries list that a
      Kit Copy uses, `concept/` included, has an entry in the Backend
      Kit's terms text. The 6 missing at the opening are added: Enemy
      Census Gap, Enemy Census Probe Stamp, Enemy Sketch and Standing
      Guard, each "Its home: this text"; CBC Inversion and System
      Guarantee Inventory, their home
      `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined
      Terms*. Idea Model and Receipt Branch, used by no Kit Copy, get
      none. The 7 old words keep their lines for the rename pass
      (decision 3).
- [x] The Backend Kit's terms text has no Glossary Name entry. Its
      opening says a Defined Term is searched for in it, and in this
      Backend Repo's own terms text.
- [x] Defined Terms, in CBC backend design, says a Defined Term a
      Backend Repo coins is defined in that Backend Repo's own terms
      text, in the form of the Backend Kit's, its home "this text";
      its header names the Record Stub as what stands on it. Its open
      question 1 loses the part this answers. Its other part, whether
      the Defined Term goes up as a lesson, is checked against Change
      and New knowledge, each in CBC backend design: answered there,
      or kept with its trigger (decisions 1 and 2).
- [x] The Backend Repo's own terms text has its Record Stub at
      `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/own-defined-terms/defined-terms.md`,
      landing at `docs/defined-terms.md`. Its header says how an entry
      is written. `delivery/container/docs/glossary.md` is gone.
- [x] `delivery/container/docs/glossary/container.md`,
      `delivery/method/docs/glossary/method.md` and
      `delivery/spring-postgres/docs/glossary/stack.md` are gone.
      `kit-files.md` lists the new Record Stub and none of the four
      files gone, none missed and none extra, by script against
      `git ls-files`.
- [x] By `git grep`, "Glossary Name" and `docs/glossary` stand on no
      line of `knowledge/adapted-cases/cbc-backend-design/`,
      `concept/` or `delivery/`. In particular:
      - the Backend Kit's writing rule 9 writes a defined thing by its
        Defined Term, as the two terms texts define it, and its
        understanding text's §2 says why, with no glossary;
      - the Entry File's records row and its paragraph on Kit Copies
        name the two terms texts;
      - the cbc-framing Agent Skill writes each thing CBC Framing
        defines, and each tag kind, into the Backend Repo's own terms
        text;
      - the apply-retrospective Agent Skill and the infra-establish
        Agent Skill's establishment walk point at the terms texts.
      On each line it changes, a word the rename item has decided is
      applied (decision 3).
- [x] `delivery/installs/pure-seed.md` copies no folder this Plan Step
      emptied, copies the new Record Stub to `docs/defined-terms.md`,
      and names no `docs/glossary`. Run whole into a scratch folder:
      each seed commit made, each copied file identical to its source,
      `docs/defined-terms.md` present and no `docs/glossary` in the
      new repo.
- [x] `delivery/README.md` and `ARCHITECTURE.md` name no file or
      folder this Plan Step removed. The rest of their account of the
      delivery waits for the Pure Seed's own Plan Step.
- [x] Our `docs/glossary.md` points at the Backend Kit's terms text
      where it pointed at a delivered glossary. Our defined-terms Agent
      Rule's rule 4 and its understanding text search no
      `delivery/*/docs/glossary/`. TODO's concept v2 item points at no
      delivered glossary.
- [x] TODO's rename item: Glossary Name is decided for the whole
      Backend Kit (decisions 1 and 2), and its sentence on the terms
      text's missing entries says what this Plan Step added.
- [x] The map's §9 rows for the four files gone say where each part
      landed. Its QUESTION-2 says the Backend Kit's glossary went
      before ours, which still goes with the rewrite's last text
      (decision 1).
- [x] ADR-0093 records decisions 1 to 3 and the ways weighed.
      `CHANGELOG.md` is unchanged (ADR-0039). It also supersedes
      ADR-0076 in part, for the Backend Kit, and ADR-0076's status
      says so.

**Known already.** The commit-messages Agent Skill has no *Gates*
section; the own items stand alone.

**At the close.**

- [x] Every link and path in the records resolves.
- [x] Every ADR a record cites exists.
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill.
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed.
- [x] New and changed text meets `.claude/rules/writing.md`.
- [x] Every commit on `glossaries-2026-12-02` follows the commit-messages Agent Skill.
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

Notes: opened 2026-12-02, a Plan Step of TODO's "Rewrite today's
Maintainer Repo into the layers model, by the map", chosen by the
reviewer: the three delivered glossaries, into the Backend Kit's
Defined Terms. The TODO item stays: it is the whole rewrite.
At the opening, by script: the three delivered glossaries list 132
Names, 29, 81 and 22; 117 already have an entry in the Backend Kit's
terms text. Of the other 15, 6 are used by a Kit Copy, 7 are old words
on Kit Copy lines, and 2 are used nowhere.
Decisions, each on the reviewer's word, before the opening:
1. the Backend Repo's own words become Defined Terms too, under the
   same Backbone Idea, whose §4, *Where it is defined*, already says
   where. The glossary, the Name Glossary Name and the glossary's
   rule 9 leave the Backend Kit now; ours stay until the rewrite's
   last text. Weighed: keeping the Backend Repo's glossary, its Name
   question left to open question 1; removing it with no home for a
   Backend Repo's own words;
2. a Backend Repo writes its own Defined Terms in one terms text of
   its own, a Record Stub in the form of the Backend Kit's: as the
   Backend Kit's own names have the terms text as their home, a
   Backend Repo's own names, of its own work, have its terms text.
   Weighed: each text that coins one, in its own *Its Defined Terms*,
   which changes the CBC Framing Exports' form and spreads the search;
3. old words change only on the lines this Plan Step changes, by the
   rename item's decided words; every other line, and the 7 old words
   the delivered glossaries defined, stay with the rename pass, due
   before the first Backend Repo's birth. Weighed: sweeping whole
   files, part of the rename pass done early.
Its stages:
1. the opening;
2. the Backend Kit's terms text: the 6 entries, Glossary Name's out,
   its opening;
3. Defined Terms, in CBC backend design: open question 1;
4. the Backend Kit's files: the new Record Stub, the old one and the
   three delivered glossaries gone, `kit-files.md`, the writing rule
   and its understanding text, the Entry File, and the lines in
   cbc-framing, apply-retrospective and the establishment walk;
5. the Pure Seed, and its whole run; `delivery/README.md`;
6. the followers: our glossary, `ARCHITECTURE.md`, TODO's two items,
   the map; our defined-terms Agent Rule and its understanding text,
   an agent commit;
7. ADR-0093;
8. the close.
Noticed for other ideas:
- TODO's "Filter a maintainer's Container Group out of this repo"
  named `delivery/container/`, gone: its Context line now names the
  Backend Kit's Adapted Cases for keeping knowledge. Whether it merges
  with "Decide whether a Maintainer Kit should exist" is that item's;
- `ARCHITECTURE.md`'s diagram: the Backend Repo's
  `.claude/approaches-on-trial/` row became `.claude/understanding/`;
  its arrow, "staged into its temp/", is today's exchange's, left for
  ARCHITECTURE's own row in the map.
Lesson written back: an Idea on TODO's rewrite item, at a Plan Step's
opening, a part of the old way checked first against the idea the
layers already hold (decision 1).
