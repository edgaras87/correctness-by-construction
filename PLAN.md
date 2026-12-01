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

## Step: Move the Backend Kit's writing Agent Rule into layer 3  (the commit-messages Agent Skill)    [~]

Goal: the Backend Kit's Adapted Case for plain writing stands in
layer 3: the writing Agent Rule beside its Adapted Understanding
Text, under
`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/`; the
old words due now gone; a birth installs it at the path a Backend
Repo reads it from today. Rule 9's glossary and the glossary files
wait for QUESTION-2.
Now: stage 4, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `writing-2026-12-01`, if it has one, is
      cut from main, and nothing of the Plan Step was done on main
      (2026-12-01, cut at `0b2b9971`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-01, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the one-home Agent Rule's Plan Step.

**The Plan Step's own items.**

- [x] `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/writing/`
      holds `understanding.md` and `rule.md`, and nothing else.
      `delivery/container/.claude/rules/writing.md` is gone
      (decision 1)
      (2026-12-01, `7e19819b`: by `ls`, 2 files in the folder; the container's `rules/` holds `delivered-copies.md` alone).
- [x] `rule.md` differs from the Agent Rule at this Plan Step's
      opening commit only by: its header names
      `.claude/understanding/writing.md`; its Decisions footer is gone.
      Rule 9's glossary wording, rule 6's and rule 9's "the project's
      glossary", its example "delivered-copies rule 4" and its line on
      a Foundation Line's value stand as they were (decisions 1 and 2)
      (2026-12-01, `7e19819b`: 1 line in, 21 out from the opening, by `git diff --stat`; *The rules* section identical to the opening, by `diff`).
- [x] The understanding text's header names where its `rule.md` lands;
      names ADR-0053, ADR-0074, ADR-0075, ADR-0076, ADR-0077, ADR-0078
      and ADR-0079 as the decisions behind it; says the glossary files
      go with rule 9 at QUESTION-2's moment; and no longer says
      anything moves "the first time the Backend Kit's files leave".
      Its opening line reads "this Backend Repo's agent"; its §2 is
      unchanged (decisions 1 and 2)
      (2026-12-01, `7e19819b` and `b91b777d`: 0 lines with "first time the Backend Kit", by `grep -c`; §2 identical to the opening, by `diff`).
- [x] Every Defined Term `rule.md` and its understanding text use has
      an entry in the Backend Kit's terms text,
      `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md`,
      by script, but those TODO's rename item names as having none,
      and Foundation Line, whose line goes with the delivered-copies
      Agent Rule. The terms text is unchanged (decision 3)
      (2026-12-01, by script: every Name matched but Approach on Trial Stage, Backbone Idea and Foundation Line; the rest titles, plurals, sentence starts and rule 9's wrong example; the terms text unchanged by `git diff` from `0b2b9971`).
- [x] TODO's rename item names Approach on Trial Stage among the
      Defined Terms with no entry (decision 3)
      (2026-12-01, `9d1b63be`).
- [x] `delivery/installs/pure-seed.md` copies `rule.md` to
      `.claude/rules/writing.md` and `understanding.md` to
      `.claude/understanding/writing.md`, in the second seed commit.
      Its copy lines, run into a scratch folder, land each file
      identical to its source. Its step 7 prompt names the writing
      Agent Rule in the second half (decision 1)
      (2026-12-01, `8f3f70d8`: the loop run into a scratch folder after the container's copy, all 4 files of the one-home and writing Agent Rules landed, each identical by `cmp`).
- [x] `delivery/README.md` names where the Agent Rule is kept and
      copied from, and its list of pinned copies places it.
      `ARCHITECTURE.md` says nothing this move makes untrue
      (2026-12-01, `8f3f70d8`: §1 and §2.2; `ARCHITECTURE.md` §2.3 read, its plural "convention Agent Rules" left for the delivered-copies Agent Rule's going: decision 5).
- [x] No Living Text points at
      `delivery/container/.claude/rules/writing.md` but by a path in
      git, by `git grep`; each pointer followed in the move's commit
      (decision 1)
      (2026-12-01, `7e19819b`, by `git grep`: only this gate's items, the map's row key, and the first source, now in git at `5c600746`).
- [x] TODO's "Bring the Backend Kit's waiting files to Change's way"
      lists no Instruction Text waiting beside an understanding text,
      and each count in it is re-measured by `git grep`, saying how.
      TODO's birth item's Idea on the step 6 check names the writing
      Agent Rule. The map's row for the file says where it went
      (2026-12-01, `9d1b63be` and `7e19819b`: the one line left on the first leaving is change-a-kit-copy's trigger; 32 lines in 20 files naming the delivered-copies Agent Rule, unchanged).
- [x] The layers of knowledge, in keeping knowledge, says nothing
      this move makes untrue
      (2026-12-01: its three rows on plain writing read, in §3's tables; nothing changed).
- [x] Our own copy, `.claude/rules/writing.md`, is unchanged
      (2026-12-01, by `git diff` from `0b2b9971`: no change).
- [x] `CHANGELOG.md` is unchanged: no entry, on the reviewer's word
      (decision 4)
      (2026-12-01, by `git diff` from `0b2b9971`: no change).

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves
      (2026-12-01, by script over the lines added since `0b2b9971`: all resolve but the map row's `docs/conventions/writing/`, a deleted manual, its cell older than this Plan Step).
- [x] Every ADR a record cites exists
      (2026-12-01, by `ls docs/adr/`: ADR-0039, ADR-0053 and ADR-0074 to ADR-0079).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-12-01, by `cmp`: the two worked examples identical).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed
      (2026-12-01, by `grep -iw` over the lines added since `0b2b9971`: none).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-12-01, each change read at its staging).
- [x] Every commit on `writing-2026-12-01` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-12-01, by script: 5 subjects to `9d1b63be`, longest 59; this commit adds one).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-12-01, by `git show --name-only` of each commit: none touches `.claude/` or `CLAUDE.md` at the root).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-12-01, `9d1b63be`: the one fact noticed placed in TODO's waiting-files item).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept
      (2026-12-01: none written, on the reviewer's word: decision 6).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-12-01: read; no line names the writing Agent Rule or the container, nothing changed).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*)
      (2026-12-01: none used).

Notes: opened 2026-12-01, the twenty-sixth Plan Step of TODO's
"Rewrite today's Maintainer Repo into the layers model, by the map",
and the last of the shared five. The Agent Rule: 123 lines, by `wc`;
its understanding text was already in layer 3. In a Backend Repo it
lands at the path it lands at today.
Decisions, each on the reviewer's word, before the opening:
1. the scope: the Agent Rule moves as `rule.md` beside its
   `understanding.md`, as the one-home Agent Rule did; a birth copies
   `rule.md` to `.claude/rules/writing.md` and `understanding.md` to
   `.claude/understanding/writing.md`, in the second seed commit,
   beside one-home, where the container brought it in the first; the
   header points at its understanding text where it lands; the
   Decisions footer goes, and its seven ADRs, ADR-0053 and ADR-0074 to
   ADR-0079, join the understanding text's header; the step 7 prompt
   names it; the step 6 check stays with its Idea on TODO's birth
   item, which names it too; every pointer to the old path is followed
   in the move's own commit (the Foundation Check, *A moved section*).
   Not now, each at a trigger already written: rule 9's glossary
   wording and the three glossary files, which go with rule 9 when the
   last text outside the layers model is rewritten
   (`temp/rewrite-map.md` §10, *Shared questions*, QUESTION-2); rule
   9's example "delivered-copies rule 4" and its line on a Foundation
   Line's value, with the delivered-copies Agent Rule (TODO's
   waiting-files item, its Idea on the Foundation Line). The
   understanding text's header says the glossary files go with rule 9,
   no longer that they move at the first leaving;
2. the understanding text's opening "this repo's agent" becomes "this
   Backend Repo's agent", the decided word. Left as they are until
   QUESTION-2, since each is a sentence on the glossary and changes
   once: rule 6's and rule 9's "the project's glossary"; the
   understanding text's §2, "This repo lists its own names". No new
   word is decided;
3. the terms text is unchanged. Foundation Line gets no entry: its
   line goes with the delivered-copies Agent Rule. Approach on Trial
   Stage gets none now, as Approach on Trial, which it is built on: no
   text under `knowledge/` defines it before the approach-drafting
   Approach on Trial is rewritten; it joins the rename item's list;
4. no `CHANGELOG.md` entry: a change of the delivery is none
   (`CHANGELOG.md`, its header comment; ADR-0039).
Found at the opening:
- old words, by `grep -ci`: in the Agent Rule, "the project" on 2
  lines, both glossary sentences; in the understanding text, "this
  repo" on 2 lines, the opening and §2;
- 4 lines of Living Text outside history point at the old path, by
  `git grep`: the understanding text's header, the first source of
  Plain writing, in CBC backend design, the map's row, and TODO's
  waiting-files item, its Idea on the Foundation Line;
- the old folder, `delivery/container/.claude/rules/`, stays, holding
  the delivered-copies Agent Rule; no line names it as the writing
  Agent Rule's home, by `git grep`;
- Defined Terms of the two files with no entry, by script: Foundation
  Line, Approach on Trial Stage, Backbone Idea, the last already in
  the rename item's list; the rest titles, plurals, sentence starts,
  and rule 9's own wrong example, "Skill Template";
- none of the map's §8 rows lands with the Agent Rule: its one row on
  writing, whether rule 10 reaches unnumbered headings, landed with
  the writing manual, and rule 10 reads "numbered or not";
- our own copy already stands in layer 4, in `.claude/`.
Decisions during the work, each on the reviewer's word:
5. the plural "convention Agent Rules" in `delivery/README.md` §2.2
   and `ARCHITECTURE.md` §2.3 is left while the delivered-copies Agent
   Rule is the one left, so each line changes once, at its going; an
   Idea on TODO's waiting-files item;
6. no lesson written: the plural came up as at the commit-plan Agent
   Skill's Plan Step, and the check on what a move makes untrue found
   it both times.
Stages:
1. the move, with decision 1 in the moved file, and the old path's
   pointers;
2. the understanding text's header and opening line;
3. the followers: the birth and its prompt, `delivery/README.md`,
   `ARCHITECTURE.md`, TODO and the map, the layers text;
4. the close.
Noticed for other ideas:
- the container's convention Agent Rules are down to one,
  delivered-copies: for TODO's waiting-files item (decision 5).
