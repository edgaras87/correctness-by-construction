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

## Step: Rewrite the exchange manual into the layers  (the commit-messages Agent Skill)    [~]

Goal: every part of the exchange manual, `docs/conventions/exchange/`,
is held by a text of the layers, or was judged not needed, and the
manual and our four exchange files are gone, the Backend Kit's waiting
until its files first leave this repo; Change is the one way a change
travels between this repo and a project repo.
Now: stage 5, the glossary and the Tiers Model's §3.3.
Gate:

**At the opening.**

- [x] The Plan Step's branch `exchange-2026-11-29`, if it has one, is cut
      from main, and nothing of the Plan Step was done on main
      (2026-11-29, cut at `eed0c9bf`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-11-29, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the map, `temp/rewrite-map.md` §9, *Every text*, and
      §10, *Shared questions*, and from the shapes manual's Plan Step.

**The Plan Step's own items.**

- [x] Each part of the manual that Change and the texts of the layers
      do not say is checked against Change, which is the main text
      (decision F): where Change missed it, Change takes an open point
      with its trigger, or a rule only where it follows from a text
      already written (`knowledge/backbone-ideas/change.md` §3, *How
      the layers fill*, its **Rules**); otherwise it is judged not
      needed. The commit that ends each names which (2026-11-29, the one
      Change missed in `0f85115a`, decision G; the rest named not needed
      in `a72724c0`).
- [x] TODO's "Land two facts from the agent's memory in the exchange
      convention" is ended the same way, and the item leaves
      (2026-11-29, `0f85115a`: the first lands in Change, decision G;
      the second is not needed).
- [x] Each lesson in §7 of the three CBC Run Readings,
      `temp/reading-run-4-2026-11-26.md`, `-5-` and `-6-`, and WORK-7,
      CBC Run Asks checked at Release's close, is ended the same way
      (2026-11-29, `a72724c0`: none needed in Change, each with why).
- [x] Each TODO item about today's exchange, its Delivery Notes, CBC
      Run Readings, CBC Run Asks and Delivery Takes, is reworded for
      Change, or leaves, each with why in its commit (decision A)
      (2026-11-29, `3f0f949b`: 10 leave, 5 reworded, 1 into Change as
      an open point).
- [x] Our four exchange files are gone: the exchange-read and
      exchange-deliver Agent Skills, the exchange-reading and
      working-a-reading Agent Rules. Each part of each is held by our
      change Adapted Cases, read-copy-changes, judge-copy-changes and
      deliver-the-kit-update, or was judged not needed, and the commit
      names where. Every agent file that named them names the new
      home: PLAN's Plan Step Form, the Foundation Check, the one-home
      and writing Agent Rules among them (2026-11-29, `6288ed3c`, and
      `6259d610` for PLAN's form and the conventions manual's
      examples; the one-home Agent Rule named none of the four).
- [x] The Backend Kit's files that hold today's way, the
      delivered-copies Agent Rule, the Record Stubs, the Entry File and
      the scratch space README, stay as they are. TODO's "Bring the
      Backend Kit's waiting files to Change's way" holds them with the
      8, its trigger the first time the Backend Kit's files leave the
      Maintainer Repo (decision I). The shapes-lifecycle Adapted
      Understanding Text's open point names that moment (2026-11-29,
      `9c703e26`; the method's files at a birth, `e533afd6`).
- [x] The 8 Adapted Understanding Texts whose Instruction Text waits
      in `delivery/container/` name the first time the Backend Kit's
      files leave the Maintainer Repo as the moment it moves, not this
      rewrite (decisions B and I). The deliver-the-kit-update
      Agent Skill's open point on where each file lands names, as its
      input, today's `delivery/<group>/` paths and the footer each
      shipped file there still carries (2026-11-29, the headers in
      `9c703e26`; the open point's input in `6288ed3c`, its moment in
      `d8ead496`).
- [x] The Pure Seed, `delivery/installs/pure-seed.md`, is unchanged
      but for one line at its top: it is rewritten at the next birth, by
      TODO's "Write the birth Agent Skill while the first Backend Repo
      is born" (decision B) (2026-11-29, `9c703e26`).
- [x] The glossary's Names of today's exchange each keep their plain
      meaning, point at the manual's last state in git, and are marked
      kept until the texts that use them are rewritten, Agent Skill
      Template among them (decision D). The Tiers Model's §3.3,
      *Upward harvest*, has gone the same way, and its header no
      longer lists it (2026-11-29, `2d1efaf2`: 16 Names).
- [x] The map's §8 row on our own forms ends: the CBC Run Reading's
      form goes with decision A; the Repo Reading's form stays in
      Change, in keeping knowledge §3.2, and whether it becomes an
      Output Shape is an open point there, its trigger the first Repo
      Reading written (decision C) (2026-11-29, `a72724c0`).
- [x] `ARCHITECTURE.md` §2.5, *The CBC Runs*, says that no CBC Run is
      read or delivered by today's way again, and that a CBC Run whose
      work resumes becomes a Backend Repo first, an open point with
      that trigger (decision A). CBC Run 3's state is true by git
      (2026-11-29, `a72724c0`: idle since 2026-10-18).
- [x] Each part the map's §9 lists for the manual has landed, or was
      judged not needed, and the commit that ends it names where
      (2026-11-29, `a72724c0`).
- [x] The manual is gone, and every Living Text that named its path,
      sections or name names where each part now stands
      (`knowledge/backbone-ideas/one-home.md` §5, *When a home moves*)
      (2026-11-29, `a72724c0` and `a6e99419`; a grep finds the path only
      in history, the `temp/` drafts, the map's snapshot rows, the
      waiting texts pinned to git, and this Plan Step's goal).

**Known already.** The commit-messages Agent Skill has no *Gates*
section; the own items stand alone.

**At the close.**

- [x] Every link and path in the records resolves (2026-11-29, by
      script over the branch's added lines: all resolve but a Backend
      Repo's own paths, two relative names in old TODO text, the map's
      row and this Plan Step's goal; ADR-0091's pin added here).
- [x] Every ADR a record cites exists (2026-11-29, by script over the
      branch's added lines).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-11-29, `cmp`: identical).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed (2026-11-29, by grep over
      the added lines; each hit still true).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-11-29, read as each commit was staged).
- [x] Every commit on `exchange-2026-11-29` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-11-29, 15 subjects before this commit, the longest 51).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-11-29, by script over the branch).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-11-29, none noticed).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept (2026-11-29, three Ideas
      of TODO's rewrite item, in this commit, since no convention
      changes before the rewrite).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-11-29, one line reworded in the agent commit after this one).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*).
      None is used: the idea reread opens when a Plan Step writes or
      rewrites a Problem Domain Idea, and this one adds lines to three.
      Its four questions are asked of each added line at staging
      (2026-11-29, none used).

Notes: opened 2026-11-29, chosen by the reviewer: the last manual
before the conventions manual, 606 lines, with 735 lines in its five
Agent Skills and Agent Rules.
Decisions at the opening, each on the reviewer's word:
- A: today's exchange goes, and Change is the one way. No CBC Run is
  read or delivered by today's way again; a CBC Run whose work resumes
  becomes a Backend Repo first. The delivery waiting for the CBC Runs
  is not sent: their kept lessons land with the texts they change
  (ADR-0089, decision 3).
- B: the 8 shipped Instruction Texts stay in `delivery/container/`
  until the first Kit Update, where deliver-the-kit-update's open point
  on where each file lands is due; the Pure Seed stays until the next
  birth. Its moment corrected by decision I.
- C: our own forms do not become Output Shapes now; the Repo Reading's
  form waits for the first Repo Reading.
- D: the glossary keeps the Names of today's exchange, pointing at the
  manual in git, until the texts that use them are rewritten, Agent
  Skill Template too, since Change needs nothing new for templates;
  only the texts this Plan Step rewrites take the new names.
- E: Change keeps its name here; its rename stays an Idea of TODO's
  "Simulate depth c, then bring the Change idea to it", and the
  pointers this Plan Step writes move with the rest then.
- F: Change is the main text, and today's exchange only input to it.
  A part Change does not say is checked against Change, never added
  as a rule from today's way: Change leaves some cases open on
  purpose, such as a Kit Copy no longer used (`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md`
  §3.7, *The cases*, its *Known, not ruled*).
- G, at stage 1: main is never rewritten, in either repo, since each
  finds the other's work by commits on it. Change, in keeping
  knowledge §3 says it, and Change, in CBC backend design §2 follows
  for the Backend Repo's half (`0f85115a`).
- H, at stage 3: ADR-0091 records decision A, superseding ADR-0036
  in whole and ADR-0089 in part (`3c5f686b`).
- I, at stage 4: the Backend Kit's files that hold today's way, the
  delivered-copies Agent Rule, the Record Stubs, the Entry File and the
  scratch space README, wait with the 8, since 45 lines in 25 shipped
  files point at delivered-copies. Decision B's moment was wrong: the
  Backend Kit's files first leave this repo at a birth, before any Kit
  Update. All wait for the first time they leave: the first Backend
  Repo's birth, or a CBC Run made one. One TODO item holds them.
The part check: §1 to §6 are held by Change, its two Problem Domain
Ideas, the layers document in keeping knowledge and one home, in CBC
backend design. Four parts no text says in the manual's words, each
weighed against Change at stage 1: the untried fix (§5.2), never
renaming or deleting a copy (§5.5), Agent Skill Templates (§5.8) and
the prompt's citations (§3.7). At the opening, none looks missed. *What it is for*, *What this is made usable
as*, *The seats*, *Why it arrives this way* and *What this does not
cover* go by QUESTION-4.
Stages:
1. the four parts, the two memory facts and the Readings' lessons,
   each checked against Change;
2. the TODO items about today's exchange;
3. our four exchange files go, and the agent files that name them
   follow;
4. the Backend Kit: its waiting files, one TODO item, the headers that
   name their moment, and the Pure Seed's line (decision I);
5. the glossary and the Tiers Model's §3.3;
6. the manual goes; every pointer, `ARCHITECTURE.md` and the map
   follow;
7. the close.
Noticed for other ideas: none yet.
