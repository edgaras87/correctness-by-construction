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

## Step: Move the cbc-framing Agent Skill into the Backend Kit's layer 3  (the commit-messages Agent Skill)    [~]

Goal: the cbc-framing Agent Skill is one Adapted Case of the Backend
Kit's CBC system design, under
`knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-framing/`,
with its Adapted Understanding Text, its Defined Terms in the Backend
Kit's terms text, and no Agent Skill Template; its other lines word
for word; `concept/` unchanged.
Now: stage 6, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `cbc-framing-2026-11-30`, if it has one, is
      cut from main, and nothing of the Plan Step was done on main
      (2026-11-30, cut at `42d2d369`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-11-30, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the map, `temp/rewrite-map.md` §9, *Every text*, and
      from the concept split's Plan Step.

**The Plan Step's own items.**

- [x] `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-framing/`
      holds `SKILL.md`, its 3 references and `understanding.md`, and
      nothing else; `delivery/method/.claude/skills/cbc-framing/` is
      gone (decisions 2 and 3) (2026-11-30, by `find`).
- [x] `SKILL.md` and the 3 references differ from their state at this
      Plan Step's opening commit only by: the Foundation Line gone; a
      header comment naming `understanding.md`; one line saying where
      its Defined Terms are; the template's sentence and the Decisions
      footer gone; Agent Skill Template gone with the template; the
      outcomes the template's check adds. CBC
      Run, CBC Run Reading, CBC Run Briefing and Glossary Name stay,
      for TODO's rename item to sweep across the Backend Kit. A diff
      against that commit shows nothing else (decision 7) (2026-11-30:
      the references 0 lines; `SKILL.md` 12 in, 15 out, each listed).
- [x] `templates/registry.md` is gone. Each of its lines is found in
      `SKILL.md`'s *The Invariant Slice Registry's outcomes* or in the
      Invariant Slice Entry Shape, or is added to the outcomes in their
      own words, or is named with the reviewer's word that it is not
      needed; CBC Run 5's two slot fixes, its FINDING-2, are checked
      first. The Invariant Slice Entry Shape's skeleton no longer
      points at the template, and `docs/glossary.md`'s Agent Skill
      Template entry names another file (decision 5). (2026-11-30:
      most found in `SKILL.md`, the workflow, the Shape or cbc-slice,
      CBC Run 5's two fixes in the Shape's skeleton; 3 added as
      outcomes 5, 7 and 8: each kill one by one, the open-slices line,
      the divergences from the CBC Run Briefing; 4 not needed, on the
      reviewer's word: the close date and verdict owner, since the
      Export Filter refuses the arrangement; "source of truth", since
      cbc-slice starts from `chosen-next`; "never a HOLDS id"; the
      order's reasons and links, held by the workflow and the Shape.)
- [x] `understanding.md` stands on CBC design, in CBC backend design,
      alone. It says why framing is an Agent Skill and why it has no
      Agent Skill Template, and names another idea only where a reason
      relies on it (decision 4). (2026-11-30: no other idea named in
      its body; Output Shapes only among its first sources, since a
      Backend Repo cannot open the Maintainer Repo.)
- [x] Every Defined Term the moved files use has an entry in the
      Backend Kit's terms text,
      `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md`,
      each naming its home: one under `knowledge/` where it has one,
      else the terms text itself. Each new entry was searched for a
      collision before it was written. The method glossary,
      `delivery/method/docs/glossary/method.md`, is unchanged
      (decision 6). (2026-11-30: 83 Names by script, 9 already
      entries, 2 plain English; 71 added: 23 from CBC design and agent
      files, 44 with this text as home, and the 4 old words kept for
      the rename sweep, each naming its home outside `knowledge/`.
      The clash search found only those 4, each the same thing. In
      `understanding.md`, "Agent Skill Template" became "a template".)
- [x] The worked example's two copies, cbc-framing's and cbc-slice's,
      are identical (2026-11-30, by `diff`).
- [x] `delivery/installs/pure-seed.md` copies the folder: `SKILL.md`
      and the references to `.claude/skills/cbc-framing/`, and
      `understanding.md` to `.claude/understanding/cbc-framing.md`. Its
      copy lines, run into a scratch folder, land each file there
      (2026-11-30: the 3 references identical to their source).
- [x] The layers of knowledge, in keeping knowledge, §3.3.2 says a CBC
      system design Adapted Case is written from CBC design, in CBC
      backend design, and says why its work is an Agent Skill in its
      own Adapted Understanding Text; its line on how CBC system design
      meets agent work, and §5's question 5, are gone. §5's question 4
      and §3's item 5 are unchanged (decisions 3 and 4). (2026-11-30:
      question 6 is now 5; no Living Text pointed at it by number.)
- [x] `delivery/README.md` and `ARCHITECTURE.md` name where the
      cbc-framing Agent Skill is kept and copied from.
- [x] TODO's "Split the concept's Agent Skills into the Backend Kit's
      CBC system design" names the four Agent Skills left; the map's
      rows for cbc-framing's 5 files say where each went.
- [x] `concept/` is unchanged, and so is the Foundation Check Agent
      Rule: cbc-slice still carries a Foundation Line (2026-11-30, an
      empty diff from main).
- [x] `CHANGELOG.md`'s Unreleased section names the Agent Skill
      Template gone and the Defined Terms moved, or the reviewer said
      it needs no entry. (2026-11-30, on the reviewer's word: the
      Added entry edited for the template and the Foundation Line;
      the Defined Terms are the delivery's, and need none.)

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves (2026-11-30: each
      path in the branch's new lines, by script; 4 name what is gone
      or sits in git, on purpose).
- [x] Every ADR a record cites exists (2026-11-30, by script).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill.
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed.
- [x] New and changed text meets `.claude/rules/writing.md`.
- [x] Every commit on `cbc-framing-2026-11-30` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-11-30: 14 before this one, the longest 52).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-11-30, by script).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-11-30, `a4fc05b5`).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept (2026-11-30: two Ideas of
      TODO's rewrite item).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*).
- [-] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*):
      none is used.

Notes: opened 2026-11-30, the seventeenth Plan Step of TODO's "Rewrite
today's Maintainer Repo into the layers model, by the map". The
cbc-framing Agent Skill: 1,354 lines in 5 files. Of the three shipped
glossaries' 138 Glossary Names, its 4 Markdown files use 74, by
script, each counted once inside the longest Name it is part of: 3
already in the Backend Kit's terms text, 23 with a home under
`knowledge/`, 48 with none, 5 of them reworded, not defined. It lands
in a Backend Repo at the same path, `.claude/skills/cbc-framing/`, so
the shipped files that point there keep working; the Maintainer
Repo's path stands in `delivery/README.md` and the map, and the
template's in 3 lines.
Decisions, each on the reviewer's word, before the opening:
1. the cbc-framing Agent Skill alone, of the split item's five;
2. its folder, `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-framing/`,
   and the birth copies it from there;
3. one Adapted Case: the Agent Skill with its references, under one
   `understanding.md`; the layers' §5 question 4 stays open;
4. adapted from one idea, CBC design, in CBC backend design; §5's
   question 5 and §3.3.2's open line answered so;
5. `templates/registry.md` dropped, each of its lines checked first;
6. the Defined Terms moved into the Backend Kit's terms text; the
   method glossary unchanged, as the concept split kept it;
7. only what the decisions need changes; the rest word for word;
8. the worked example moves unchanged.
Diverged, at stage 1, on the reviewer's word: of decision 7's 5 words
to reword, 4 stay: CBC Run, CBC Run Reading, CBC Run Briefing and
Glossary Name. The Backend Kit's Record Stubs and Entry File use
them too, and "this repo", the rewording first tried, reads as the
Maintainer Repo when read here. TODO's rename item sweeps them and
"this repo" kit-wide, at the first Backend Kit files leaving or the
restyle (`3979e087`, `5bc35b64`).
Taken to TODO before the opening: the renames widened to cbc-framing
and cbc-slice (`8acd6516`); the five CBC Agent Skills' restyle
(`ffff5c8c`), and in it whether the worked example stays
(`42d2d369`).
Stages:
1. the move, with the minimal changes, and the twin's matching line
   in cbc-slice's copy;
2. the template dropped, its lines checked;
3. `understanding.md`;
4. the Defined Terms;
5. the followers: the birth, `delivery/README.md`, `ARCHITECTURE.md`,
   the layers, TODO and the map, `CHANGELOG.md`;
6. the close.
Noticed for other ideas:
- Defined Terms, in CBC backend design, §2's rules have each entry
  adapted from a home elsewhere; 44 entries now have the Backend
  Kit's terms text itself as home, a case the rules do not name
  (stage 4). Placed: that idea's §5, question 2, on the reviewer's
  word.
