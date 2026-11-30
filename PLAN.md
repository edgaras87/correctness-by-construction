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

## Step: Move the cbc-slice Agent Skill into the Backend Kit's layer 3  (the commit-messages Agent Skill)    [~]

Goal: the cbc-slice Agent Skill is one Adapted Case of the Backend
Kit's CBC system design, under
`knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-slice/`,
beside cbc-framing, with its Adapted Understanding Text and its
Defined Terms in the Backend Kit's terms text; its other lines word
for word; a birth installs it at `.claude/skills/cbc-slice/`;
`concept/` unchanged.
Now: stage 5, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `cbc-slice-2026-11-30`, if it has one, is
      cut from main, and nothing of the Plan Step was done on main
      (2026-11-30, cut at `a3ef72b8`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-11-30, in the Plan Step's opening commit, `4c9a43e7`).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the cbc-framing Plan Step.

**The Plan Step's own items.**

- [x] `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-slice/`
      holds `SKILL.md`, its 3 references and `understanding.md`, and
      nothing else; `delivery/method/.claude/skills/cbc-slice/` is
      gone (decisions 2 and 3)
      (2026-11-30, by `find`).
- [x] `SKILL.md` and the 3 references differ from their state at this
      Plan Step's opening commit only by: the Foundation Line gone; a
      header comment naming `understanding.md`; one line saying where
      its Defined Terms are. The two lines that say CBC Run stay, for
      TODO's rename item to sweep across the Backend Kit. A diff
      against that commit shows nothing else (decision 7)
      (2026-11-30: the references 0 lines; `SKILL.md` 4 in, 1 out).
- [x] The worked example's two copies, cbc-framing's and cbc-slice's,
      are identical
      (2026-11-30, by `diff`).
- [x] `understanding.md` stands on CBC design, in CBC backend design,
      §7, *The Invariant Slice*, alone, and names
      `concept/04-cbc-slice.md` among its first sources. No moved file
      holds a Fact Reference into `concept/` (decisions 4 and 5)
      (2026-11-30: its body names no other idea; the chapter is its one first source).
- [x] Every Defined Term the moved files use has an entry in the
      Backend Kit's terms text,
      `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md`,
      each naming its home: one under `knowledge/` where it has one,
      else the terms text itself. Each new entry was searched for a
      collision before it was written. The method glossary,
      `delivery/method/docs/glossary/method.md`, is unchanged
      (decision 6)
      (2026-11-30: 65 Names by script, the understanding text's included; 55 already entries, 9 added, 8 with this text as home and Plan Step Gate from records. The clash search found only the same things. The Red Run entry capitalizes Evidence Test).
- [x] Defined Terms, in CBC backend design, holds the answer to its
      §5 question 2 in §2's rules: a Defined Term no text under
      `knowledge/` defines has the Backend Kit's terms text as its
      home. The question is gone from §5 (decision 6)
      (2026-11-30, `39f1b32b`, with the terms text's header).
- [x] `delivery/installs/pure-seed.md` copies the folder: `SKILL.md`
      and the references to `.claude/skills/cbc-slice/`, and
      `understanding.md` to `.claude/understanding/cbc-slice.md`. Its
      copy lines, run into a scratch folder, land each file there
      (2026-11-30: a loop over both Agent Skills; 10 files landed, each identical to its source).
- [x] `delivery/README.md` and `ARCHITECTURE.md` name where the
      cbc-slice Agent Skill is kept and copied from
      (2026-11-30, `4750a273`, with ARCHITECTURE's rule row rewritten on the reviewer's word).
- [x] The layers of knowledge, in keeping knowledge, says nothing this
      move makes untrue
      (2026-11-30: §3 item 5, §3.3.2, §3.5 and §5 read; nothing changed).
- [x] TODO's "Split the concept's Agent Skills into the Backend Kit's
      CBC system design" names the three Agent Skills left and their
      lines, by script. Each count of shipped Foundation Lines in TODO
      matches `git grep`. The map's rows for cbc-slice's 4 files say
      where each went, and its §8 row on Fact References into the
      concept says how it was decided (decision 5)
      (2026-11-30: 2,554 lines; 4 Foundation Lines by `git grep`).
- [x] `concept/` is unchanged, and so is the Foundation Check Agent
      Rule
      (2026-11-30, an empty diff from main).
- [x] `CHANGELOG.md`'s Unreleased section names the move, or the
      reviewer said it needs no entry
      (2026-11-30, on the reviewer's word: the Added entry edited for both Agent Skills).

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves
      (2026-11-30: each path in the branch's new lines, by script; 6 name what is gone or where a file lands, on purpose).
- [x] Every ADR a record cites exists
      (2026-11-30: none cited in new lines).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-11-30, by `diff`).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed
      (2026-11-30, by script: 3 hits, the Now line, the Form and a title).
- [x] New and changed text meets `.claude/rules/writing.md`.
- [x] Every commit on `cbc-slice-2026-11-30` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-11-30: 13 before this one, the longest 51).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-11-30, by script).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-11-30: both folded into TODO, `cc5badac` and `34b4236a`).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept
      (2026-11-30: two Ideas of TODO's rewrite item, `054193b2`).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-11-30: nothing in it touched by this Plan Step).
- [-] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*):
      none is used.

Notes: opened 2026-11-30, the eighteenth Plan Step of TODO's "Rewrite
today's Maintainer Repo into the layers model, by the map", and the
second of the split item's five. The cbc-slice Agent Skill: 968 lines
in 4 files. Of the shipped glossaries' Glossary Names, its 4 files use
64, by script: 55 already entries in the Backend Kit's terms text, 9
new, 1 with a home under `knowledge/` (Plan Step Gate), 8 with none.
It lands in a Backend Repo at the same path, `.claude/skills/cbc-slice/`,
so the shipped files that point there keep working; the Maintainer
Repo's path stands in `delivery/README.md` and the map.
Decisions, each on the reviewer's word, before the opening:
1. the cbc-slice Agent Skill alone, of the four left; the stack's
   three wait on the split item's question whether the stack is only
   more input to the backend case;
2. its folder, `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-slice/`,
   beside cbc-framing, and the birth copies it from there; its name
   waits for TODO's rename item;
3. one Adapted Case: the Agent Skill with its 3 references, System
   Readiness among them, under one `understanding.md`; the layers'
   §5 question 4 stays open; whether System Readiness becomes an
   Adapted Case of its own is an Idea of TODO's restyle item
   (`a3ef72b8`);
4. adapted from one idea, CBC design, in CBC backend design, §7;
5. the map's §8 row, a Fact Reference from the method's texts to each
   part of a concept chapter they use, answered by the layers: the
   headers carry the link, `concept/04-cbc-slice.md` is a first
   source, and no Fact Reference points into `concept/`, which the
   split item may retire;
6. the Defined Terms in the Backend Kit's terms text, the 9 new ones
   added; the terms text is the home of a Defined Term no text under
   `knowledge/` defines, answering Defined Terms, in CBC backend
   design, §5 question 2; the method glossary unchanged;
7. only 3 lines change: the Foundation Line goes, a header comment
   and a line on the Defined Terms come; the rest word for word, the
   worked example and the two CBC Run lines among it.
Found at the opening:
- the map's §8 row lands with the method's texts, and the cbc-framing
  Plan Step did not raise it; decision 5 answers it for both;
- TODO's Foundation Line Idea, in "Bring the Backend Kit's waiting
  files to Change's way", counts 6 shipped files; `git grep` finds 5, since
  cbc-framing's move, and 4 after this one. Fixed in stage 4.
Stages:
1. the move, with the 3 changes;
2. `understanding.md`;
3. the Defined Terms, and question 2's answer;
4. the followers: the birth, `delivery/README.md`, `ARCHITECTURE.md`,
   the layers, TODO and the map, `CHANGELOG.md`;
5. the close.
Noticed for other ideas:
- CBC design and CBC design, in CBC backend design, both leave System
  Readiness out: its only home is the Backend Kit's terms text.
  READINESS-2, "the repo builds, runs, and tests run", is a backend
  fact, which §7 may lack (decision 4). Placed: the restyle item's
  System Readiness Idea, on the reviewer's word (`cc5badac`).
- Defined Terms, in CBC backend design: 9 of the Backend Kit's files
  say Backbone Idea in their header's "What it stands on" line, and
  the terms text has no entry for it. Whether a header line is a use
  is not said (stage 2). Placed: TODO's rename item, on the
  reviewer's word; a header line counts, and Backend Repo, Problem
  Domain and Records Table lack entries too (`34b4236a`).
