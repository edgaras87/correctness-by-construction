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

## Step: The first Exploration Repo, from project idea to birth  (the commit-messages Agent Skill; the explore-project-idea Agent Skill, drafted here)    [~]

Goal: the first Exploration Repo stands beside this repo, its brief
worked on an `exploring` branch and made main by a cleanup, and it is
born as the first Backend Repo with the Backend Kit copies the
reviewer chose; how it was explored is kept as this repo's own
Adapted Case, on trial.
Now: stage 6, the close; stage 5 re-cut to TODO.
Gate:

**At the opening.**

- [x] The Plan Step's branch `exploration-2026-11-30`, if it has one,
      is cut from main, and nothing of the Plan Step was done on main
      (2026-11-30, cut at `a18da4f8`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-11-30, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: none covers exploring a
      project idea, so the Plan Step writes this repo's own Adapted
      Case for it, on trial (decision 4); the birth uses
      `delivery/installs/pure-seed.md`, or what stage 5 makes of it
      (2026-11-30, `2c5c1ae3`: the explore-project-idea Agent Skill
      and its understanding text).

**The Plan Step's own items.**

- [x] `.claude/skills/explore-project-idea/SKILL.md` and
      `.claude/understanding/explore-project-idea.md` stand. The
      understanding text defines Exploration Repo in its §1, says
      what it stands on, and how its trial ends. The Agent Skill's
      stages say what was done, each changed in a commit of its own
      when the work showed it wrong. `docs/glossary.md` does not list
      Exploration Repo (decisions 4 and 5) (2026-12-01: the Agent Skill's stages changed in 14 agent commits of their own; the trial's close at `2931d000`).
- [-] ~~The Exploration Repo exists at `~/IdeaProjects/<name>`. Its first
      commit sits on `exploring`, and main did not exist before the
      cleanup.~~ (struck at stage 2: main starts at the Hygiene Base,
      `8b21e240`; the next item replaces it)
- [x] The Exploration Repo exists at `~/IdeaProjects/<name>`. Its first
      commit holds the Hygiene Base alone, on main, and main held
      nothing more before the cleanup (2026-12-01: `~/IdeaProjects/prepaid-balance`, its first commit `bf7afe4`).
- [x] `ARCHITECTURE.md` §2.5's table has a row for it: where it lives,
      and its state. The state matches the repo at the close
      (decision 7) (2026-12-01: *brief done*, as the repo stands).
- [-] ~~The brief on the Exploration Repo's main states the project
      idea: what it would do; who it is for, and their problem;
      whether it is worth building; what it needs; what can go wrong;
      what is in and out; what kind of project it is; no promise set.
      Each include and exclude carries its why (decision 2).~~ (struck
      at stage 3: the brief starts with the business behind it,
      `22763608`; the next item replaces it)
- [x] The brief on the Exploration Repo's main states, first, the
      business behind the project idea: who wants it built, what that
      business does, what it needs, and its goal. Then the project
      idea: what it would do; who it is for, and their problem;
      whether it is worth building; what it needs; what can go wrong;
      what is in and out; what kind of project it is; no promise set.
      Each include and exclude carries its why (decision 2) (2026-12-01: `BRIEF.md` at `2063709` there).
- [x] Each dead end and each rejected option of the exploring is
      written, with its why, on main, before main moved (2026-12-01: its *Rejected options*, in `2063709` there).
- [-] ~~Main was made once, from a clean branch, on the reviewer's
      word. `exploring` is local, and has never been pushed.~~ (struck
      at stage 2: main exists from the first commit, `8b21e240`; the
      next item replaces it)
- [-] ~~Main moved once, by fast-forward to a clean branch, on the
      reviewer's word. `exploring` is local, and has never been pushed.~~
      (struck at stage 4: main takes the brief without a clean branch,
      `bdeac287`; the next item replaces it)
- [x] Main moved once: the finished brief, in one commit on main, on
      the reviewer's word, its `BRIEF.md` as it stands at `exploring`'s
      tip. `exploring` is local, and has never been pushed (2026-12-01: `2063709` there; no remote).
- [-] ~~The Exploration Repo is born on top of the brief. Its birth
      entry names one Delivery Pin, ours. What the delivery left out
      of the Backend Kit is written, with its reason (decision 8).~~
      (struck at stage 5, by a re-cut: the Backend Kit's waiting files
      come first; moved to TODO's "Write the birth Agent Skill while
      the first Backend Repo is born")
- [-] ~~TODO's "Write the birth Agent Skill while the first Backend
      Repo is born" says what stage 5 did: the Pure Seed used as it
      is, or the birth Agent Skill written from it, and what is left.~~
      (struck at stage 5, by the same re-cut; moved to the same TODO
      item, which takes what stage 5 found)
- [x] TODO's "Sort the simulation of what passes between the repos,
      and drop it" says §5.0 has landed, and where (2026-12-01, `f8df712d`).

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves (2026-12-01: each path not found here is another repo's, relative to a group under `delivery/`, a command or a git ref).
- [x] Every ADR a record cites exists (2026-12-01, by script).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill (2026-12-01: the worked example's two copies byte-identical).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed (2026-12-01).
- [x] New and changed text meets `.claude/rules/writing.md` (2026-12-01).
- [x] Every commit on `exploration-2026-11-30` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*) (2026-12-01: 42 subjects to `c3343926`, the longest 61, none past 70).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*) (2026-12-01, by script; each agent-only commit scoped `docs(agent)`).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*) (2026-12-01: both to TODO's rename item, `f8df712d`).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept (2026-12-01: into the Adapted Case itself, and its trial note; none for the concept or the playbook).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*) (2026-12-01: no line changes).
- [-] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*):
      none is used; the Adapted Case's trial note is the first own
      item's, written at stage 6.

Notes: opened 2026-11-30. From the 2026-11-30 night entry's Next:
a small Backend Repo first, the Backend Kit as it stands. The
Exploration Repo is §5.0 of
`temp/common-ground/between-repos-simulation.md`, taken on the
reviewer's word: brief first, birth after. The birth is its §5.1.
The project idea: a prepaid balance, chosen by the reviewer from the
agent's suggestion, kept in `temp/prepaid-balance-suggestion.md` and
deleted at the close.
Decisions, each on the reviewer's word, before the opening:
1. the Exploration Repo for any kind of project; only the birth is
   for backends, the Backend Kit being the only kit;
2. the brief made true of any kind of project: whether the project
   idea is worth building, and what it needs, added; what is hostile
   in it, the draft's CBC words, left to the cbc-framing Agent Skill
   after a Backend Repo's birth (`9ea9a732`, on the reviewer's word
   after stage 1's review);
3. a Plan Step, not a small TODO item;
4. the layers way: this repo's own Adapted Case at layer 4, on trial,
   not an Approach on Trial, since approach-drafting is not yet
   rewritten into the layers
   (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §3.4, *The layer of a repo's work*);
5. its Instruction Text an Agent Skill, explore-project-idea, started
   by the human; Exploration Repo its Defined Term, in its
   understanding text;
6. the birth kept out of it: stage 5 uses the Pure Seed, or writes
   the birth Agent Skill from it;
7. the register a row in `ARCHITECTURE.md` §2.5's table; its title
   left for TODO's rename item;
8. what the birth delivers, the whole Backend Kit or a part, decided
   at stage 5. A part breaks the Pure Seed's one idea, "delivers
   everything and decides nothing", and changes its copy steps.
   Decided at stage 5: the whole Backend Kit, the stack included;
   moved to TODO's "Write the birth Agent Skill while the first
   Backend Repo is born" at the re-cut.
Open, each with its trigger:
- what context an Exploration Repo gets delivered, so it can be
  explored in isolation: the first exploring runs from this repo, on
  the reviewer's word (`c6e91163`); weighed at the close, against
  what the first brief took from here;
- where the Repo Register lives: Change, in keeping knowledge
  defines it, and no file holds it yet
  (`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §1, *Its Defined Terms*).
  The birth writes the Backend Repo's row in it (§3.2 there).
  Moved to TODO's birth item at the re-cut. The first choice weighed: the same table,
  `ARCHITECTURE.md` §2.5, the Exploration Repo's row taking the
  *settled snapshot*. Another, the reviewer's: a column naming each
  row's kind, CBC Run, Exploration Repo or Backend Repo, in place of
  the note under the table (`4b35e3c4`). The kind changes at the
  birth, from Exploration Repo to Backend Repo, and the name stays;
- how the birth meets a repo that already exists: the Pure Seed makes
  a new repo and its hygiene commit, `.gitignore`, `.gitattributes`
  and `.editorconfig`. The Exploration Repo now starts the same way,
  main at the Hygiene Base (`8b21e240`). What stays open: its main
  also holds the brief above that commit, where the Pure Seed's main
  holds nothing more. Moved to TODO's birth item at the re-cut.
Stages:
1. the Adapted Case drafted: the understanding text and the Agent
   Skill, in an agent commit;
2. the Exploration Repo made, and its register row;
3. the brief worked, at the reviewer's pace;
4. the cleanup, and main moved;
5. ~~the birth, its delivery decided first;~~ re-cut on 2026-12-01:
   the Backend Kit's waiting files come first, and the birth opens a
   Plan Step of its own later, from TODO's "Write the birth Agent
   Skill while the first Backend Repo is born";
6. the close: the trial's note in the understanding text.
For the close, from stages 3 and 4:
- three open points of the understanding text's §7, *Open*, had
  their triggers fire, and are weighed at stage 6:
  - *The Maintainer Repo's context in the brief*: the brief took two
    sections of the agent's suggestion, and three mistakes drawn
    from its likely invariants, on the reviewer's word;
  - *Where the exploring runs*: fired by the same brief;
  - *Where exploring ends and framing begins*: the three risks in
    the system, retries, races and timeouts, kept as what the
    business fears;
- for the trial's note: the first draft carried three assumptions
  from the frozen draft, and practice overturned each: only the
  brief in the first commit (`c8f0b3a1`), no main until the cleanup
  (`8b21e240`), a clean branch (`bdeac287`). The Agent Skill and its
  understanding text changed in 10 agent commits in one use.
Noticed for other ideas:
- the cbc-framing Agent Skill still calls its input the CBC Run
  Briefing, an old word; the brief is its natural replacement. For
  TODO's "Consider renaming five noun-named Agent Skills, and the
  Backend Kit's old words".
- the cbc-framing Agent Skill commits its input, unchanged, at
  `docs/system/framing/briefing.md`; with `BRIEF.md` already on an
  Exploration Repo's main, that is a second copy. A frozen record, or
  a pointer to `BRIEF.md`: decided when cbc-framing first runs in a
  born Exploration Repo.
