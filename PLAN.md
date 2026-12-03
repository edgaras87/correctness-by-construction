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

## Step: The rewrite's close  (the commit-messages Agent Skill, the Foundation Check)    [~]

Goal: TODO's "Rewrite today's Maintainer Repo into the layers model,
by the map" is done: every row of the map is settled, the texts kept
outside the layers model rest on nothing the rewrite retired,
`README.md` and `ARCHITECTURE.md` say what stands, and the item leaves
TODO.
Now: stage 7, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `rewrite-close-2026-12-03` is cut from
      main, and nothing of the Plan Step was done on main (2026-12-03,
      cut at `7a362ca8`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-03, in the opening commit, `8ec8ef88`).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the earlier Plan Steps of the rewrite (2026-12-03,
      `8ec8ef88`).

**The Plan Step's own items.**

- [x] The Foundation Check names no folder of a text that is going,
      and borrows no Defined Term from `docs/models/`. Its
      understanding text, `.claude/understanding/foundation-check.md`,
      says how it now finds a text others stand on (2026-12-03,
      `c0eaea88`: by its header's "What stands on it" line).
- [x] Each of the 12 Glossary Names whose home is in `docs/models/` is
      decided with the reviewer, and the decision applied (2026-12-03,
      decision 2, `1e5363f5`).
- [x] `docs/models/idea-to-output.md` and `docs/models/tiers.md` each
      hold only sections that Living Text outside `knowledge/` and
      `.claude/understanding/` still uses, or are gone. Every pointer
      to them resolves. By `git grep` (2026-12-03: both gone,
      `1e5363f5`, `cc5afa07`; each pointer left names them in git at
      `3ff99c86`).
- [x] `docs/glossary.md` lists only Names that Living Text outside
      `knowledge/` and `.claude/understanding/` still uses, each
      pointing at a home that exists. By script (2026-12-03: 48 Names,
      each used; 20 gone, `1e5363f5`, `acf556be`, `7311e8d7` and this
      commit; every pointer resolves, live or in git, but 6 paths
      named as examples or gone folders).
- [x] Every row of the map's §9 reads landed, gone, in place, or kept
      with its reason and trigger. None reads "open" (2026-12-03: the
      glossary's row was the last; rows read by script).
- [x] Each of the map's 6 §8 rows with no decision is decided with
      the reviewer, or goes back to TODO as an item of its own
      (2026-12-03, decisions 5 to 10, `0a54fec4`).
- [x] The rewrite item's Ideas on writing a new idea into the layers
      are weighed for New knowledge: each placed, or judged not
      needed (the item's own Idea, 2026-12-02) (2026-12-03, decisions
      11 and 12).
- [x] `README.md` and `ARCHITECTURE.md` are read whole and say what
      stands after the rewrite. Every path they name resolves
      (2026-12-03, `d83b9554`, `d80e7d0a`; by script, but
      `docs/concept/`, a path in a Backend Repo).
- [x] The fate of `temp/rewrite-map.md` is decided with the reviewer,
      and carried out (2026-12-03, decision 15: it goes, `4416419d`,
      `0c079117`).
- [x] TODO's rewrite item leaves TODO. Each other TODO line that waits
      on the rewrite names what it waits on now (2026-12-03, decision
      16, this commit).

**Known already.** The commit-messages Agent Skill has no *Gates*
section. The Foundation Check governs every commit that stages
`docs/models/`, and its *A moved section* part governs each section
that moves or goes. The own items stand alone.

**At the close.**

- [x] Every link and path in the records resolves (2026-12-03, by
      script over the branch's added lines: all but the gone models and
      map named as gone, a git ref, and a path in CBC Run 6).
- [x] Every ADR a record cites exists (2026-12-03, by script: 7
      cited, none missing).
- [x] Each pair of copies agrees, such as the worked example in the
      frame-the-system Agent Skill and in the build-the-next-slice Agent Skill
      (2026-12-03, by `cmp`: identical).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed (2026-12-03, by `grep` of
      the added lines and the two rewritten pages: one, §2.5's "today's
      way", now "the old exchange", fixed in this commit).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-12-03: the new titles by rule 10, by script; the drafts
      read before each was staged).
- [x] Every commit on `rewrite-close-2026-12-03` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-12-03, by script: 18 subjects, longest 55, none past 70).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-12-03, by script: 5 agent commits, none straddling).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-12-03: one, the stack's sideways tie, a TODO item in this
      commit).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept (2026-12-03: the rewrite's
      lessons on writing a new idea, three rules, `8e488753`; those on a
      home that moves, a TODO item; this Plan Step's own slips go to
      the devlog).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-12-03: its opening changed, `9ea832a0`; the records table
      and local rules still hold).

Notes: opened 2026-12-03, on the reviewer's word, as one Plan Step
for what the rewrite has left before the birth (devlog 2026-12-02,
night, *Next*). auto-run stays in place, its trigger changed first, on
main (`7a362ca8`).
At the opening, by script: the glossary holds 68 Names, 12 of them
homed in `docs/models/`, 5 in the Idea-to-Output Model and 7 in the
Tiers Model. Outside history and `temp/`, `docs/models/` is named in
19 files. Of the map's §9 rows, 6 are not settled: auto-run, the
Foundation Check, `docs/baselines/spring-slice-reference.md` and the
glossary, none of them landed, gone or in place; and the two models,
whose parts have landed but which still stand. Only the glossary's
row reads "open". Of its 11 §8 rows, 6 have no decision.
Decisions:
1. on the reviewer's word: the Foundation Check's step 1 checks a
   text whose header has a "What stands on it" line, 81 texts by
   script, and its steps say "a text others stand on" in place of
   the borrowed Canonical Description (`c0eaea88`). `concept/` leaves
   the check: a frozen copy that nothing stands on.
2. on the reviewer's word: both models go whole (`1e5363f5`,
   `cc5afa07`). Output Form, Chain Link and Canonical Description
   leave the glossary, used nowhere; CBC Run points at the Backend
   Kit's terms text; the other 8 Names point at their section in git
   at `3ff99c86`, kept while a text uses them. Weighed: each model
   trimmed to the sections still used, two half-texts kept only to
   define old words.
3. on the reviewer's word: TODO's "Move the Tiers Model to the
   Concept Garden" goes, its text gone, and "Release concept v2"
   loses its `docs/models/` sub-item (`1e5363f5`).
4. on the reviewer's word: the 14 Glossary Names no text governed by
   writing rule 9 uses go, and 4 kept entries that named one say it
   in plain words (`acf556be`). The 51 left are counted again at the
   close, after stage 5, for own item 4.
5. on the reviewer's word: the map's §8 row "Sweep the drafts for
   words that read as walking commits" closes with no new item. No
   Living Text holds such words, by `git grep`. The one draft that
   does, `temp/common-ground/between-repos-simulation.md`, is frozen,
   and goes with its own TODO item.
6. on the reviewer's word: the map's §8 row "The problem file's next
   pass" becomes an Idea on TODO's "Confirm the Common Ground Problem
   in the reviewer's words", done in the same reading. That item's
   trigger is this Plan Step's close, and it reads the same file
   whole.
7. on the reviewer's word: the map's §8 row on the CBC Runs'
   Approaches on Trial and check scripts splits by when each is
   needed. The birth Approach on Trial becomes an Idea on TODO's
   birth item, input to the birth Agent Skill. Checks and identity,
   release and the scripts go back to TODO as one item, its trigger
   the first Backend Repo's first Release, or a check it needs that a
   CBC Run already wrote.
8. on the reviewer's word: the map's §8 row on how much a CBC Run
   records goes back to TODO as "Decide how much a Backend Repo
   records against what it builds". Its trigger is the first Backend
   Repo's first Release, measured as CBC Runs 4 and 6 were. Both
   numbers came from repos born from the old texts.
9. on the reviewer's word: the map's §8 row on writing rule 10 and
   unnumbered headings closes as decided. Rule 10 has said "numbered
   or not" since `f6d34daa` and `1d08632e`. By `git grep`, 58
   headings in the Backend Kit carry a gloss, Agent Skill Stage
   headings left out. 33 sit in the five CBC Agent Skills, rewritten
   with TODO's "Rewrite the five CBC Agent Skills in today's plain
   style". Of the other 25, 18 are forms of an entry, such as a
   playbook's Step heading or an Output Shape's SLICE heading. 7 are
   titles: three Output Shapes' *What is exempt, and why*, the backlog
   Record Stub's three, and the commit-plan Agent Skill's *Summary*.
   On the reviewer's word, the 7 stay as older text, fixed when work
   next touches their file, with no item. Weighed: a TODO item to
   retitle them before the birth.
10. on the reviewer's word: of `docs/baselines/`, only the playbook
    v2 and the Spring slice reference stay. The startup snippet, the
    `CLAUDE.md` template v1 and walk 1's capture go, in git at
    `71024dfd`: their comparison is used up, or needs a CBC Run, and
    none is born now. TODO's "Read the frozen CLAUDE template's
    stance bullets against a full CBC Run's derived Entry File" goes
    with them. The playbook v2 waits on the first Backend Repo's first
    Release, a TODO item of its own.
11. on the reviewer's word: the rewrite item's 39 Ideas, by subject.
    15 on the rewrite's own process end with it, kept in git. 12 on
    writing a new idea are weighed now against New knowledge, own
    item 7. 9 on a home that moves and 3 of other ideas' subjects go
    to TODO as one item, "Weigh the rewrite's lessons on a home that
    moves, for one home and the Foundation Check", its trigger the
    next Plan Step that moves or removes a home.
12. on the reviewer's word: of the 12 Ideas on writing a new idea,
    8 are held already: 14, 18 and 37 by New knowledge §3; 7 and 28
    by the layers; 10, 11 and 19 by one home and the layers' links.
    8 and 9 become a rule each in the layers' §3.1 and §3.2: an idea
    states what holds, and a lived case is named only in its header.
    13 becomes a rule in New knowledge §6: a new text's name says its
    subject. 24 is not placed: it ties Adapted Cases sideways, against
    the layers' §3.3 (Noticed for other ideas).
13. on the reviewer's word: `README.md` and `ARCHITECTURE.md` are
    written whole in the layers model's words, from their forms, today's
    text as input (`d83b9554`, `d80e7d0a`, `a6d78f97`). Weighed: only
    the false lines fixed, which keeps the old picture's words and
    their Glossary Names alive.
14. on the reviewer's word: `CLAUDE.md`'s opening names the Maintainer
    Repo (`9ea832a0`), and TODO's Maintainer Kit item waits on a second
    Maintainer Repo (`7311e8d7`). Its timing differs from the layers'
    open question 1, three Maintainer Repos: kept, since the item
    weighs whether a kit should exist at all.
15. on the reviewer's word: `temp/rewrite-map.md` goes, its work done,
    in git at `2cb32800`. Its 21 pointers outside PLAN and the rewrite
    item take the in-git form. No live fact lived in it alone.
    Weighed: kept in `temp/`, a plan with no work left.
16. on the reviewer's word: the rewrite item leaves TODO. The 11 items
    whose trigger it was keep their words, each marked fired: 10 on
    2026-12-03, at this close, and one on 2026-11-27, at records' Plan
    Step. Which comes next is the reviewer's, at the close.
Its stages:
1. the opening;
2. the Foundation Check: its two ties to `docs/models/` decided with
   the reviewer, then applied, an agent commit apart;
3. the two models and the glossary: each Glossary Name, by script,
   with the Living Text that still uses it; each decided with the
   reviewer, then applied;
4. the map's open rows: §9's glossary row, §8's 6 rows, and the Ideas
   weighed for New knowledge;
5. `README.md` and `ARCHITECTURE.md`, rewritten last;
6. the followers: TODO, the map's fate, the rewrite item leaving TODO;
7. the close.
Noticed for other ideas:
- the understanding texts of the cbc-bootstrap and infra-serve
  Adapted Cases point at infra-establish's for why the three are one
  stack's: a sideways tie, against the layers' §3.3, *The Adapted
  Case layer*. The shared reason belongs in the idea above them. For
  TODO, at the close (decision 12).

---
