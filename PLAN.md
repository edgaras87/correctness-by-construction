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

## Step: Move the Backend Kit's commit-messages Agent Skill into layer 3  (the commit-messages Agent Skill)    [~]

Goal: the Backend Kit's Adapted Case for commit messages stands whole
in layer 3: the commit-messages Agent Skill beside its Adapted
Understanding Text, under
`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/`; the
old words in it gone; a birth installs it at the path a Backend Repo
reads it from today.
Now: stage 4, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `commit-messages-2026-12-01`, if it has
      one, is cut from main, and nothing of the Plan Step was done on
      main (2026-12-01, cut at `7a932258`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-01, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the commit-plan Agent Skill's Plan Step.

**The Plan Step's own items.**

- [x] `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/commit-messages/`
      holds `understanding.md` and `SKILL.md`, and nothing else.
      `delivery/container/.claude/skills/` is gone (decision 1)
      (2026-12-01, `aac7cf73`: by `ls`, 2 files in the folder; the container's `.claude/` holds `approaches-on-trial/` and `rules/`).
- [x] `SKILL.md` differs from the Agent Skill at this Plan Step's
      opening commit only by: its header names
      `.claude/understanding/commit-messages.md`; its Decisions footer
      is gone. No line of it says CBC Run, Concept Deliverer, "this
      project", "this repo" or "delivered", by `grep -i`
      (2026-12-01, `aac7cf73`: 0 lines with the five, by `grep -ci`; 1 line in, 13 out from the opening, by `git diff --stat`).
- [x] The understanding text's header names where its `SKILL.md`
      lands; names ADR-0038, ADR-0049 and ADR-0083 as the decisions
      behind it; and no longer says it moves "the first time the
      Backend Kit's files leave". Its opening line reads "this Backend
      Repo's agent" (decisions 1 and 2)
      (2026-12-01, `aac7cf73` and `8af1cd9a`).
- [x] Every Defined Term `SKILL.md` and its understanding text use has
      an entry in the Backend Kit's terms text,
      `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md`,
      by script, but those TODO's rename item names as having none.
      The terms text is unchanged (decision 3)
      (2026-12-01, by script: every Name matched but Approach on Trial and Backbone Idea, which TODO's rename item lists; the rest outside specifications' names, the title and sentence starts; the terms text unchanged by `git diff` from `7a932258`).
- [x] `delivery/installs/pure-seed.md` copies `SKILL.md` to
      `.claude/skills/commit-messages/SKILL.md` and `understanding.md`
      to `.claude/understanding/commit-messages.md`, in the second seed
      commit. Its copy lines, run into a scratch folder, land each file
      identical to its source. Its step 7 prompt names ten Agent
      Skills, commit-messages among them. Its pointer to the Agent
      Skill's *The agent's own files* names the path in layer 3
      (decision 1)
      (2026-12-01, `aa29604f` and `aac7cf73`: the loop run into a scratch folder after the container's copy, all 10 files of its 5 Agent Skills landed, each identical by `cmp`).
- [x] `delivery/README.md` names where the Agent Skill is kept and
      copied from, and its list of pinned copies places it. Neither its
      §2.2 nor `ARCHITECTURE.md` §2.3 says the container holds
      convention Agent Skills. `ARCHITECTURE.md` says nothing else
      this move makes untrue (decision 1)
      (2026-12-01, `aa29604f` and `7ef802ba`: 0 lines with "convention Agent Skill" in the two, by `grep -i`; `ARCHITECTURE.md` read, §2.3 the one line).
- [x] No Living Text points at
      `delivery/container/.claude/skills/commit-messages/`, nor at
      `delivery/container/.claude/skills/` as a home of any Agent
      Skill, but by a path in git, by `git grep`; each pointer to the
      file followed in the move's commit (decision 1)
      (2026-12-01, `aac7cf73` and `7ef802ba`, by `git grep`: only this gate's items and Notes, paths in git, the map's row keys, and TODO's new Idea quoting the old folder as its case).
- [x] TODO's "Bring the Backend Kit's waiting files to Change's way"
      lists 1 Instruction Text, without this one, and each count in it
      is re-measured by `git grep`, saying how; its Idea on the plural
      "convention Agent Skills" is gone, done. TODO's birth item's Idea
      on the step 6 check names the commit-messages Agent Skill. TODO's
      rename item says where the three noun-named Agent Skills are
      shipped from now. The map's row for the file says where it went
      (2026-12-01, `7ef802ba` and `aac7cf73`: 2 lines in 2 texts, against 3 in 3 at `7a932258`; 32 lines in 20 files naming the delivered-copies Agent Rule, unchanged).
- [x] TODO's rewrite item has an Idea: a move's pointer check greps
      the old folder too, not only the old file (decision 1)
      (2026-12-01, `7ef802ba`).
- [x] The layers of knowledge, in keeping knowledge, says nothing
      this move makes untrue
      (2026-12-01: its three rows on commit messages read, in §3's tables; nothing changed).
- [x] Our own copy, `.claude/skills/commit-messages/SKILL.md`, is
      unchanged
      (2026-12-01, by `git diff` from `7a932258`: no change).
- [x] `CHANGELOG.md` is unchanged: no entry, on the reviewer's word
      (decision 4)
      (2026-12-01, by `git diff` from `7a932258`: no change).

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves
      (2026-12-01, by script over the lines added since `7a932258`: all resolve but the map row's `docs/conventions/commit-messages/`, a deleted manual, its cell older than this Plan Step, and `.claude/shapes`, a Backend Repo's path in the Notes).
- [x] Every ADR a record cites exists
      (2026-12-01, by `ls docs/adr/`: ADR-0038, ADR-0039, ADR-0049 and ADR-0083).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-12-01, by `cmp`: the two worked examples identical).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed
      (2026-12-01, by `grep -iw` over the lines added since `7a932258`: none).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-12-01, each change read at its staging).
- [x] Every commit on `commit-messages-2026-12-01` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-12-01, by script: 5 subjects to `7ef802ba`, longest 66; this commit adds one).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-12-01, by `git show --name-only` of each commit: none touches `.claude/` or `CLAUDE.md` at the root).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-12-01: none noticed).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept
      (2026-12-01, `7ef802ba`: the one lesson, decided before the opening, an Idea on TODO's rewrite item).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-12-01: read; no line names the commit-messages Agent Skill or the container, nothing changed).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*)
      (2026-12-01: none used).

Notes: opened 2026-12-01, the twenty-fifth Plan Step of TODO's
"Rewrite today's Maintainer Repo into the layers model, by the map",
and the fourth of the shared five. The Agent Skill: 141 lines, by
`wc`, alone in its folder; its understanding text was already in
layer 3. It is the container's last Agent Skill. In a Backend Repo
it lands at the path it lands at today.
Why this one: the reviewer's choice; it and the writing Agent Rule
tie at 4 files pointing at their delivered paths, by `git grep -l`.
Decisions, each on the reviewer's word, before the opening:
1. `SKILL.md` moves beside its `understanding.md`, as the commit-plan
   Agent Skill did; a birth copies it in the same loop,
   `SKILL.md` to `.claude/skills/commit-messages/` and
   `understanding.md` to `.claude/understanding/commit-messages.md`,
   in the second seed commit, where the container brought it in the
   first; the header points at its understanding text where it lands;
   the Decisions footer goes, and its ADRs, ADR-0038, ADR-0049 and
   ADR-0083, join the understanding text's header; the step 7 prompt
   names ten Agent Skills; the step 6 check stays with its Idea on
   TODO's birth item, which names it too; every pointer to the old
   path is followed in the move's own commit, the Pure Seed's line on
   *The agent's own files* to the path in layer 3, which the
   Maintainer Repo reads (the Foundation Check, *A moved section*).
   At the followers: TODO's rename item, which says the three
   noun-named Agent Skills are shipped in
   `delivery/container/.claude/skills/`, untrue of two since their
   moves and of all three after this one; the plural "convention Agent
   Skills" in `delivery/README.md` §2.2 and `ARCHITECTURE.md` §2.3,
   whose TODO Idea fires with this move. The miss is recorded: the
   pointer checks of the visual-comparison and commit-plan moves
   grepped the old file, never the old folder;
2. the understanding text's "this repo's agent" becomes "this Backend
   Repo's agent", the decided word; the Agent Skill holds no old
   word. Left as they are: "a project record", plain English for the
   work's records against the agent's own files; its three Fact
   References "commit messages, kept in the Maintainer Repo"; the
   example subject "docs: close Step 2 in PLAN". No new word is
   decided;
3. the terms text is unchanged: every Defined Term the two files use
   has an entry, but Approach on Trial and Backbone Idea, both in the
   rename item's list; Conventional Commits and SemVer are outside
   specifications' names, not Defined Terms;
4. no `CHANGELOG.md` entry: a change of the delivery is none
   (`CHANGELOG.md`, its header comment; ADR-0039).
Found at the opening:
- old words, by `grep -ci`: in the Agent Skill, none; in the
  understanding text, "this repo" on 1 line;
- 4 lines of Living Text outside history point at the old path, by
  `git grep`: the understanding text's header, the first source of
  Commit messages, in CBC backend design, the map's row, and the Pure
  Seed's line 366;
- 1 line of TODO points at the old folder as the three Agent Skills'
  home: the rename item's Context;
- step 2's footer strip names `.claude/skills`, absent from the
  container after the move, as `.claude/shapes` already is; TODO's
  birth item holds the Idea on that step under `bash -e`, and nothing
  changes;
- none of the map's §8 rows lands with the Agent Skill;
- our own copy already stands in layer 4, in `.claude/`.
Stages:
1. the move, with decision 1 in the moved file, and the old path's
   pointers;
2. the understanding text's decisions and opening line;
3. the followers: the birth and its prompt, `delivery/README.md`,
   `ARCHITECTURE.md`, TODO and the map, the layers text;
4. the close.
Noticed for other ideas:
