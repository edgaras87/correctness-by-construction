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

## Step: Move the Backend Kit's one-home Agent Rule into layer 3  (the commit-messages Agent Skill)    [~]

Goal: the Backend Kit's Adapted Case for one home stands whole in
layer 3: the one-home Agent Rule beside its Adapted Understanding
Text, under
`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/`; the
old words in it gone; a birth installs it at the path a Backend Repo
reads it from today.
Now: stage 4, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `one-home-2026-12-01`, if it has one, is
      cut from main, and nothing of the Plan Step was done on main
      (2026-12-01, cut at `9a3f109b`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-01, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the visual-comparison Agent Skill's Plan Step.

**The Plan Step's own items.**

- [x] `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/one-home/`
      holds `understanding.md` and `rule.md`, and nothing else.
      `delivery/container/.claude/rules/one-home.md` is gone
      (decision 1)
      (2026-12-01, `b0933dba`: by `ls`, 2 files in the folder; the old file gone).
- [x] `rule.md` differs from the Agent Rule at this Plan Step's
      opening commit only by: its header names
      `.claude/understanding/one-home.md`; its Decisions footer is
      gone; the lines of decisions 2 and 3. No line of it says Concept
      Deliverer, "this project" or "delivered", by `grep -i`, and
      Living Text is bold nowhere in it
      (2026-12-01, `b0933dba`: 0 lines with the three and 0 bold Living Text, by `grep -ci`; 5 lines in, 17 out from the opening, by `git diff --stat`).
- [x] Rule 6 reads "this Backend Repo writes" and "A Kit Copy has
      none: its decisions are the Maintainer Repo's" (decision 2)
      (2026-12-01, `b0933dba`).
- [x] The understanding text's header names its `rule.md` beside it,
      and where it lands; names ADR-0053, ADR-0065, ADR-0070, ADR-0078
      and ADR-0079 as the decisions behind it; and no longer says it
      moves "the first time the Backend Kit's files leave". Its
      opening line reads "this Backend Repo's agent"
      (decisions 1 and 2)
      (2026-12-01, `b0933dba` and `a728109e`; where it lands only, as its precedent was ticked: decision 5).
- [x] The Backend Kit's terms text,
      `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md`,
      has one entry added, Living Text, its home
      `knowledge/backbone-ideas/one-home.md` §1, *Its Defined Terms*,
      and nothing else changed. Every other Defined Term `rule.md` and
      its understanding text use has an entry, by script, but those
      TODO's rename item names as having none (decision 3)
      (2026-12-01, `a728109e`: 1 line in, by `git diff --stat` from `9a3f109b`; by script, every Name matched but Approach on Trial and Backbone Idea, the rest titles, plurals and sentence starts).
- [x] TODO's rename item names Approach on Trial among the Defined
      Terms with no entry (decision 3)
      (2026-12-01, `ae098587`).
- [x] `delivery/installs/pure-seed.md` copies `rule.md` to
      `.claude/rules/one-home.md` and `understanding.md` to
      `.claude/understanding/one-home.md`, in the second seed commit.
      Its copy lines, run into a scratch folder, land each file
      identical to its source. Its step 7 prompt names the one-home
      Agent Rule in the second half (decision 1)
      (2026-12-01, `368eca66`: run into a scratch folder after the container's copy, both files landed, each identical by `cmp`).
- [x] `delivery/README.md` names where the Agent Rule is kept and
      copied from, and its list of pinned copies places it.
      `ARCHITECTURE.md` says nothing this move makes untrue
      (2026-12-01, `368eca66`: §1 and §2.2; `ARCHITECTURE.md` §2.3 read, true of the writing and delivered-copies Agent Rules, the one-home Agent Rule never named there).
- [x] No Living Text points at
      `delivery/container/.claude/rules/one-home.md` but by a path in
      git, by `git grep`; each pointer followed in the move's commit
      (decision 1)
      (2026-12-01, `b0933dba`, by `git grep`: only this gate's items, the map's row key, and the first source, now in git at `f6dbb82e`).
- [x] TODO's "Bring the Backend Kit's waiting files to Change's way"
      lists 3 Instruction Texts, without this one, and each count in
      it is re-measured by `git grep`, saying how. TODO's birth item's
      Idea on the step 6 check names the one-home Agent Rule. The
      map's row for the file says where it went
      (2026-12-01, `ae098587` and `b0933dba`: 4 lines in 4 texts, against 5 in 5 at `9a3f109b`; 32 lines in 20 files naming the delivered-copies Agent Rule, unchanged).
- [x] The layers of knowledge, in keeping knowledge, says nothing
      this move makes untrue
      (2026-12-01: its three rows on one home read, in §3's tables; nothing changed).
- [x] Our own copy, `.claude/rules/one-home.md`, is unchanged
      (2026-12-01, by `git diff` from `9a3f109b`: no change).
- [x] `CHANGELOG.md` is unchanged: no entry, on the reviewer's word
      (decision 4)
      (2026-12-01, by `git diff` from `9a3f109b`: no change).

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves
      (2026-12-01, by script over the lines added since `9a3f109b`: all resolve but the map row's `docs/conventions/facts-in-sync/`, a deleted manual, its cell older than this Plan Step).
- [x] Every ADR a record cites exists
      (2026-12-01, by `ls docs/adr/`: ADR-0039, ADR-0053, ADR-0065, ADR-0070, ADR-0078 and ADR-0079).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-12-01, by `cmp`: the two worked examples identical).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed
      (2026-12-01, by `grep -iw` over the lines added since `9a3f109b`: none).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-12-01, each change read at its staging).
- [x] Every commit on `one-home-2026-12-01` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-12-01, by script: 5 subjects to `ae098587`, longest 60; this commit adds one).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-12-01, by `git show --name-only` of each commit: none touches `.claude/` or `CLAUDE.md` at the root).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-12-01: none noticed).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept
      (2026-12-01: none written, on the reviewer's word: decision 6).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-12-01: read; no line names the one-home Agent Rule or the container, nothing changed).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*)
      (2026-12-01: none used).

Notes: opened 2026-12-01, the twenty-third Plan Step of TODO's
"Rewrite today's Maintainer Repo into the layers model, by the map",
and the second of the shared five. The Agent Rule: 53 lines, by
`wc`; its understanding text was already in layer 3. In a Backend
Repo it lands at the path it lands at today.
Why this one: of the four left, it ties with the commit-plan Agent
Skill for the fewest files pointing at its delivered path, 3 by
`git grep -l`, and is the smallest.
Decisions, each on the reviewer's word, before the opening:
1. `rule.md` moves beside its `understanding.md`, as the
   shapes-lifecycle Agent Rule did; a birth copies `rule.md` to
   `.claude/rules/one-home.md` and `understanding.md` to
   `.claude/understanding/one-home.md`, in the second seed commit,
   beside shapes-lifecycle, where the container brought it in the
   first; the header points at its understanding text where it
   lands; the Decisions footer goes, and its ADRs, ADR-0053,
   ADR-0065, ADR-0070, ADR-0078 and ADR-0079, join the understanding
   text's header as the decisions behind it; the step 7 prompt is
   read and names it; the step 6 check stays with its Idea on TODO's
   birth item, which names it too; every pointer to the old path is
   followed in the move's own commit (the Foundation Check, *A moved
   section*);
2. the old words go by the words TODO's rename item already decided:
   rule 6's "this project" becomes "this Backend Repo", and "the
   Concept Deliverer's" becomes "the Maintainer Repo's"; the
   understanding text's "this repo's agent" becomes "this Backend
   Repo's agent". New: rule 6's "A delivered copy" becomes "A Kit
   Copy", the Backend Kit's Defined Term for it. Left as it is: the
   header's "The CBC Run's seat", a past text's real title. No new
   word is decided for the whole Backend Kit;
3. Living Text gets an entry in the Backend Kit's terms text, adapted
   from its home, `knowledge/backbone-ideas/one-home.md` §1, *Its
   Defined Terms*; the rule keeps its sentence, unbolded. Approach on
   Trial gets none now: no text under `knowledge/` defines it before
   the approach-drafting Approach on Trial is rewritten, and it joins
   the rename item's list of Defined Terms with none;
4. no `CHANGELOG.md` entry: the move, the words and the entry are
   all delivery, and a change of the delivery is none
   (`CHANGELOG.md`, its header comment; ADR-0039).
Found at the opening:
- old words, by `grep -ci`: in the rule, Concept Deliverer on 1 line,
  "this project" on 1, "delivered" on 1; in the understanding text,
  "this repo" on 1, and CBC Run on 1, the past title;
- 3 lines of Living Text outside history point at the old path, by
  `git grep`: the understanding text's header, the first sources of
  One home, in CBC backend design, and the map's row;
- Defined Terms of the two files with no entry in the terms text, by
  script: Living Text, Approach on Trial, Backbone Idea, the last
  already in the rename item's list; Concept Deliverer, which goes;
- none of the map's §8 rows lands with the Agent Rule;
- our own copy already stands in layer 4, in `.claude/`.
Decisions during the work, each on the reviewer's word:
5. the gate's item on the understanding text's header is ticked as
   its precedent, the visual-comparison Agent Skill's, was: the
   header names where the rule lands, never `rule.md` beside it,
   which is untrue in a Backend Repo;
6. no lesson written: the divergence was small, raised before
   staging, and the last Plan Step's lesson held, every pointer
   followed in the move's commit with no conflict.
Stages:
1. the move, with decisions 1 to 3 in the moved file, and the old
   path's pointers;
2. the understanding text's decisions and opening line, and the
   terms text's entry;
3. the followers: the birth and its prompt, `delivery/README.md`,
   `ARCHITECTURE.md`, TODO and the map, the layers text;
4. the close.
Noticed for other ideas:
