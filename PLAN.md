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

## Step: Move the stack's three Agent Skills into the Backend Kit's layer 3  (the commit-messages Agent Skill)    [~]

Goal: the cbc-bootstrap, infra-establish and infra-serve Agent Skills
are each one Adapted Case of the Backend Kit's CBC system design,
under `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/`,
beside cbc-framing and cbc-slice, each with its Adapted Understanding
Text and its Defined Terms in the Backend Kit's terms text; their
other lines word for word; a birth on Spring and PostgreSQL installs
them at `.claude/skills/`; `concept/` unchanged.
Now: stage 5, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `stack-2026-11-30`, if it has one, is
      cut from main, and nothing of the Plan Step was done on main
      (2026-11-30, cut at `0dc37e56`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-11-30, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the cbc-slice Plan Step.

**The Plan Step's own items.**

- [x] `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/`
      holds `cbc-bootstrap/`, `infra-establish/` and `infra-serve/`.
      Each holds its `SKILL.md`, its references and Agent Skill
      Templates as they stood, and `understanding.md`, and nothing
      else. `delivery/spring-postgres/.claude/` is gone, and
      `delivery/spring-postgres/docs/glossary/stack.md` stays,
      unchanged (decisions 2, 3 and 4)
      (2026-11-30, by `find`: 9, 11 and 2 files; `delivery/spring-postgres/` holds `docs/` alone; the glossary's diff from the opening empty).
- [x] Each `SKILL.md` differs from its state at this Plan Step's
      opening commit only by: the Foundation Line gone; a header
      comment naming `understanding.md`; one line saying where its
      Defined Terms are; the Decisions footer gone, from cbc-bootstrap
      and infra-establish. The 16 references and Agent Skill Templates
      show no change. The lines that say CBC Run stay, for TODO's
      rename item to sweep across the Backend Kit. A diff against that
      commit shows nothing else (decision 5)
      (2026-11-30: 12 lines in, 24 out, all in the 3 `SKILL.md` files; the 16 others 0 lines).
- [x] Each `understanding.md` stands on CBC design, in CBC backend
      design, §7, *Ready for an Invariant Slice*, alone; says its
      Agent Skill is for a Backend Repo on Spring and PostgreSQL; and
      names among its first sources the ADRs its old footer cited,
      ADR-0008 and ADR-0013 where it had one. No moved file holds a
      Fact Reference into `concept/` (decisions 3 and 5)
      (2026-11-30, `41eda47e`: infra-establish's says Spring and PostgreSQL in its §2; cbc-bootstrap's and infra-serve's point at that §2, so the reason has one home, on the reviewer's word; no `concept/` in the moved files, by `git grep`).
- [x] Every Defined Term the moved files use has an entry in the
      Backend Kit's terms text,
      `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md`,
      each naming its home: one under `knowledge/` where it has one,
      else the terms text itself. Each new entry was searched for a
      collision before it was written. The method and stack
      glossaries are unchanged (decision 4)
      (2026-11-30, `a02cf42c`: 50 Names by script, the understanding texts' included; 26 already entries, 24 added; the clash search found none).
- [x] `delivery/installs/pure-seed.md` copies the three in a loop of
      their own: `SKILL.md`, the references and the Agent Skill
      Templates to `.claude/skills/<name>/`, and `understanding.md`
      to `.claude/understanding/<name>.md`. Its comment says a
      Backend Repo on another stack leaves the loop out. Its copy
      lines, run into a scratch folder, land each file there
      (decision 2)
      (2026-11-30, `7031c2fe`: 32 files landed, the method's two included, each identical to its source).
- [x] `delivery/README.md` and `ARCHITECTURE.md` name where the three
      are kept and copied from, and what the Stack Group still holds
      (2026-11-30, `f243ad31`).
- [x] The Foundation Check's step 2 and the Change Walk's search for
      Foundation Lines name only the convention kind. TODO's "Bring
      the Backend Kit's waiting files to Change's way" counts the
      shipped files with a Foundation Line by `git grep`, and holds
      the Idea on the 3 lines that give `concept v1` as an example
      (decision 7)
      (2026-11-30, `b86d69dc` and `e0516816`; 1 Foundation Line left, by `git grep`; the Idea in `33baef52`).
- [x] TODO's "Split the concept's Agent Skills into the Backend Kit's
      CBC system design" holds one job, what a Backend Repo's reader
      gets in place of `concept/`, with its trigger the layers' §5
      question 2 answered (decision 6)
      (2026-11-30, `33baef52`: retitled "Decide what a Backend Repo's reader gets in place of `concept/`").
- [x] TODO's rename item counts the CBC Run lines across the Backend
      Kit by script. Each count of shipped files in TODO matches `git
      grep`. The map's rows for the 19 moved files say where each went
      (2026-11-30, `33baef52`: "CBC Run" 73 lines in 24 layer-3 files besides cbc-framing's; the delivered-copies count fixed to 42 in 23, on the reviewer's word).
- [x] The layers of knowledge, in keeping knowledge, says nothing this
      move makes untrue
      (2026-11-30, `fc1d2c08`: item 5's moment for `concept/`'s fate tied to question 2; §3.3.2 and §3.5 read, nothing else changed).
- [x] `concept/` is unchanged
      (2026-11-30, an empty diff from main).
- [x] `CHANGELOG.md`'s Unreleased section names the move, or the
      reviewer said it needs no entry
      (2026-11-30, `0955d9f8`: the stack's Added entry edited).

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves
      (2026-11-30: each path in the branch's new lines, by script; 27 name a Backend Repo's path, the map's old keys or pinned git, on purpose).
- [x] Every ADR a record cites exists
      (2026-11-30: ADR-0008, ADR-0013 and ADR-0029).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-11-30, by `diff`).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed
      (2026-11-30, by script: 7 hits, none about this change).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-11-30: the new titles checked against rule 10).
- [x] Every commit on `stack-2026-11-30` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-11-30: 13 before this one, the longest 62).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-11-30, by script).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-11-30: the one fact folded into TODO's restyle item, `6f1440bb`).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept
      (2026-11-30: three Ideas of TODO's rewrite item, `9863e4d5`).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-11-30: nothing in it touched by this Plan Step).
- [-] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*):
      none is used.

Notes: opened 2026-11-30, the nineteenth Plan Step of TODO's "Rewrite
today's Maintainer Repo into the layers model, by the map", and the
last three of the split item's five. The three Agent Skills: 2,554
lines in 19 files, by `wc`. Of the shipped glossaries' Glossary Names,
their files use 50, by script: 26 already entries in the Backend
Kit's terms text, 24 new, 22 of them the stack glossary's and 2 the
container's, Agent Skill Template and Master Copy. They land in a
Backend Repo at the same paths, `.claude/skills/<name>/`, so the
shipped files that point there keep working.
Decisions, each on the reviewer's word, before the opening:
1. the three in one Plan Step: one idea, CBC design §7, one stack,
   one copy loop at the birth;
2. each beside cbc-framing and cbc-slice, under
   `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/`,
   since the layers keep a group, then a folder per Adapted Case; the
   stack is said by the birth's loop of their own and by each
   understanding text; the Stack Group keeps the stack glossary;
3. one Adapted Case per Agent Skill, each with its `understanding.md`;
   the Agent Skill Templates move as they are, since they are stack
   files a Backend Repo copies, not text an Agent Skill or an Output
   Shape holds;
4. the Defined Terms in the Backend Kit's terms text, the 24 new
   ones added with the terms text as their home; the stack glossary
   unchanged;
5. 4 kinds of change, in the `SKILL.md` files alone: the Foundation
   Line goes; a header comment and a line on the Defined Terms come;
   the Decisions footer goes, its ADRs to the understanding text's
   first sources, as at cbc-framing. The rest word for word, the
   CBC Run lines among it;
6. `concept/` stays shipped and unchanged; the split item narrows to
   what replaces it, triggered by the layers' §5 question 2: 43 lines
   in 13 shipped files besides the three name the concept, by `git grep`;
7. the 2 lines that tell the agent what to do with a `concept v1` or
   a model Foundation Line change now; the 3 that use `concept v1`
   as an example go with the last Foundation Line, an Idea on TODO's
   waiting-files item.
Found at the opening:
- TODO's rename item counts "CBC Run" on 10 lines in 6 files; the
  three add 58 lines in 15 files, by `grep`. Fixed in stage 4.
- no file has carried a model Foundation Line since before this Plan
  Step; the Foundation Check's step 2 still names one. Decision 7
  covers it.
- the map's §8 rows: none lands with the stack; the method's row on
  Fact References into the concept is decided, and decision 5 keeps
  to it.
Stages:
1. the move, with the 4 changes;
2. the three `understanding.md` texts;
3. the Defined Terms;
4. the followers: the birth, `delivery/README.md`, `ARCHITECTURE.md`,
   the Change Walk, TODO and the map, `CHANGELOG.md`; then the
   Foundation Check, in an agent commit of its own;
5. the close.
Noticed for other ideas:
- two of the Agent Skill Templates, `readme-prerequisites.md` and
  `readme-run-test.md`, are README section skeletons: forms the agent
  fills with its own words, which cbc-framing's understanding text §2
  argues against. The other 7 are stack files. For TODO's restyle
  item (stage 2) Placed: the restyle item, on the reviewer's
  word (`6f1440bb`).
