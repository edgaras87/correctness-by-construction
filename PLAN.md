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

## Step: The Backend Kit's words, before the birth  (the commit-messages Agent Skill, the Foundation Check)    [~]

Goal: the Backend Kit's texts, under
`knowledge/adapted-cases/cbc-backend-design/`, use only the words
TODO's "Consider renaming five noun-named Agent Skills, and the
Backend Kit's old words" decides: cbc-framing and cbc-slice carry
their new names, each old word is retired, renamed or kept with an
entry, and every Defined Term they use has one.
Now: stage 7, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `kit-words-2026-12-02` is cut from main,
      and nothing of the Plan Step was done on main (2026-12-02, cut
      at `1654a253`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-02, in the opening commit, `325bf62c`).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the earlier Plan Steps of the rewrite (2026-12-02,
      `325bf62c`; stages 4 to 6 under a Commit Plan, `d3235513` to
      `d334819f`).

**The Plan Step's own items.**

- [x] The cbc-framing Agent Skill is `frame-the-system`, and the
      cbc-slice Agent Skill is `build-the-next-slice`: their folders,
      their `name:` lines and their files' names. By `git grep`
      outside history, the old names stand on no line of Living Text
      but where named as old (2026-12-02, `d5d645cd`, `dc1b6fc2`,
      `a592bccf`; kept: past Plan Steps' names, the concept chapters'
      files, source lines in git, the map's rows for the gone
      `delivery/method/` files).
- [x] Each decided word stands in its decided form on every line of
      the Backend Kit: "CBC Run", "this repo" and "this project",
      where they mean the reader's own repo, read "this Backend Repo";
      "Concept Deliverer" reads "Maintainer Repo"; "the next CBC Run"
      reads "the next Backend Repo"; CBC Run Reading, Glossary Name,
      Approach on Trial and Approach on Trial Stage stand nowhere. A
      line that keeps "CBC Run" names a real CBC Run, born before
      2026-11-29 (2026-12-02, `a4860fa1` to `be3a3300`, `c0dbbbbe`; by
      script over the Backend Kit and `concept/`, the text joined and
      its case ignored: each retired word on 0 lines).
- [x] The terms text's CBC Run entry is narrowed to the repos born
      before 2026-11-29, and the Backend Kit has a Backend Repo entry
      (2026-12-02, `be3a3300`; the Backend Repo entry stood already).
- [x] Each Name built on "CBC Run" that is still used, CBC Run
      Briefing, CBC Run Hand-off and CBC Run Birth, is decided with
      the reviewer (§37's decision 3b) and applied (2026-12-02:
      decisions 1 and 3, `6dd9727a`; CBC Run Birth stood in no Backend
      Kit text).
- [x] Concept Repo, CBC Run Hand-off, Pure Seed and Work Approach,
      which lost their definition with the glossaries, are each
      decided with the reviewer and applied (2026-12-02: decisions 3
      to 6, `6dd9727a`, `34a47f85`).
- [x] Every Defined Term the Backend Kit's texts use, a header line's
      too, has an entry in the terms text or a row in the text's
      Borrow Table. By script (2026-12-02, `be3a3300`: the Backend
      Kit's capitalized phrases listed, each candidate read; Backbone
      Idea, Problem Domain and Plan Step Form gained entries; the rest
      were defined, or English, SQL or product names).
- [x] The establishment walk's *The Names defined here* repeats no
      entry of the terms text in bold (2026-12-02, `be3a3300`: it
      names them in plain words, retitled *Where its words are
      defined*).
- [x] Framing's input, committed at `docs/system/framing/briefing.md`,
      is decided with the reviewer: a frozen record, or a pointer to
      `BRIEF.md`. The `frame-the-system` Agent Skill says which
      (2026-12-02: decision 2, a pointer, `6dd9727a`).
- [x] `CHANGELOG.md`'s [Unreleased] entries name the two Agent Skills
      by their new names (2026-12-02, `e37539b0`).
- [x] TODO's rename item leaves TODO. Each other TODO line and map row
      that names an old name or word points at the new one
      (2026-12-02, `e37539b0`, `d5d645cd`; lines that tell a past
      Plan Step keep its words).

**Known already.** The commit-messages Agent Skill has no *Gates*
section. The Foundation Check stages `concept/` only if a concept
chapter names cbc-framing or cbc-slice; its *A moved section* part
governs the renamed folders and files. The own items stand alone.

**At the close.**

- [x] Every link and path in the records resolves (2026-12-02, by
      script over the branch's added lines: every path, but those
      inside a Backend Repo and the gone `delivery/method/` files named
      as gone; every section number and title).
- [x] Every ADR a record cites exists (2026-12-02, by script over
      the branch's added lines).
- [x] Each pair of copies agrees, such as the worked example in the
      frame-the-system Agent Skill and in the build-the-next-slice Agent Skill
      (2026-12-02, by `cmp`: the two worked examples are identical).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed (2026-12-02, by `grep` of
      the added lines: the hits name the concept's homes and a README
      section's arrival, neither changed here; the one "not yet",
      CBC Run 4's, became true in `f81ff987`).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-12-02: the two new titles by rule 10, the second fixed in
      `f81ff987`; two changed headings keep their file's form, a word
      changed in each: READINESS-6, in its series' "ID — title", and
      the playbook's first heading).
- [x] Every commit on `kit-words-2026-12-02` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-12-02, by script: 17 subjects, longest 57, none past 70).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-12-02, by script: 1 agent commit, `dc1b6fc2`, the rest
      project ones).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-12-02: two; one an Idea on TODO's birth item, `e37539b0`,
      one fixed in place on the reviewer's word, `f81ff987`).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept (2026-12-02: one, a word
      sweep's script missing a wrapped or capitalized form, 4 and 3
      times; the commit-plan Agent Skill §4 already asks for the text
      joined, and the devlog entry records the case).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-12-02: no line names a word or Agent Skill this Plan Step
      changed; none changed).

Notes: opened 2026-12-02, TODO's rename item, due before the first
Backend Repo's birth. The reviewer chose it after the model-placing
Approach on Trial went (`82e9f9b0`). TODO's "Rewrite the five CBC
Agent Skills in today's plain style" stays for after the birth: it
changes the same lines again, a cost taken to keep this light.
At the opening, by `git grep` over the Backend Kit and
`delivery/`: "CBC Run" on 129 lines in 29 files; "this repo" on 66
in 24; "this project" on 9 in 8; "Concept Deliverer" on 4 in 3;
"CBC Run Reading" on 7 in 3; "Approach on Trial" on 6 in 5;
"Glossary Name" on none. The Names built on "CBC Run": CBC Run
Briefing 16 times, CBC Run Reading 8, CBC Run Hand-off 1, CBC Run
Birth 1. cbc-framing and cbc-slice stand in 42 files of Living Text.
Decisions:
1. on the reviewer's word: CBC Run Briefing becomes Project Brief,
   an Exploration Repo's `BRIEF.md`, defined in the Backend Kit's
   terms text. Its entry there named our auto-run Approach on Trial
   as its home, a file no Backend Repo holds, and a Backend Repo born
   from an Exploration Repo already holds the text. Weighed: CBC Run
   Briefing kept, which keeps "CBC Run" in a repo that is none; "the
   brief", one word, not a Name.
2. on the reviewer's word: framing makes no copy of the Project
   Brief. The `frame-the-system` Agent Skill names `BRIEF.md` and the
   commit it read it at; git keeps that version unchanged, so a claim
   of no divergence can still be checked. Nothing private needs
   removing: the brief was written in the repo. Weighed: the copy at
   `docs/system/framing/briefing.md` kept, the same text twice in one
   repo; the choice left to framing's first run in `prepaid-balance`,
   which ships a rule already expected to change.
3. on the reviewer's word: the playbook's line on questions for one
   repo reads "Questions for one Backend Repo alone come in its
   Project Brief, never here." CBC Run Hand-off leaves the Backend
   Kit, with no entry: it named the text this repo prepared for a
   full-auto CBC Run, which no Backend Repo gets. Weighed: the Name
   kept with an entry; the line cut, which loses the rule that keeps
   one repo's questions out of the playbook.
4. on the reviewer's word: the PLAN Record Stub's comment and the
   playbook's header say the Maintainer Repo makes the swap at birth,
   in place of the Pure Seed. Pure Seed leaves the Backend Kit, with
   no entry: a Backend Repo needs who made the swap, not our script's
   name, and the file goes with TODO's birth item. Weighed: the Name
   kept with an entry, for a file about to go; the birth Agent Skill
   named, not yet written nor named.
5. on the reviewer's word: the changelog Record Stub's placeholder
   loses "A Concept Repo versions its concepts."; the SemVer example
   stays. Concept Repo leaves the Backend Kit, with no entry: the
   example fits a repo that keeps ideas, and no Backend Repo is one.
   Weighed: the Name kept with an entry; the sentence reworded for the
   Maintainer Repo, true but no help to a Backend Repo's own choice.
6. on the reviewer's word: the playbook's opening item reads "How the
   Plan Step's work is done is known: …". Work Approach leaves the
   Backend Kit, with no entry: its one definition is in this repo's
   glossary, which points at the Idea-to-Output Model, and the line
   already says what it can be. Weighed: the Name kept with an entry.
   This repo's own Plan Step Form keeps the Name until the glossary
   goes.
Its stages:
1. the opening;
2. the word list: every old word and Name, by script, each with its
   decision; the open ones decided with the reviewer, one at a time;
3. the two renames, with every pointer: the Backend Kit's files, then
   ours, an agent commit apart;
4. the words applied, file group by file group;
5. the terms text: the missing entries, CBC Run narrowed, the
   establishment walk's repeats;
6. the followers: TODO, the map, the glossary, `CHANGELOG.md`;
7. the close.
Noticed for other ideas:
- the Backend Kit's Entry File and README stub say the problem arrives
  after the birth; a Backend Repo born from an Exploration Repo holds
  `BRIEF.md` from its birth. For TODO's birth item: placed there as an
  Idea, in commit 8.
- the frame-the-system workflow's *Open* says "CBC Run 4's is not yet
  read" about the several-owners case. CBC Run 4 was read on
  2026-11-26, and its reading counts no Responsibility Area. Fixed in
  place, on the reviewer's word (`f81ff987`).

---
