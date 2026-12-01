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

## Step: Move the Backend Kit's Output Shapes into layer 3  (the commit-messages Agent Skill)    [~]

Goal: the Backend Kit's Adapted Case for Output Shapes stands whole
in layer 3: the shapes-lifecycle Agent Rule beside its Adapted
Understanding Text, taking the change-a-kit-copy way, and the 4
Output Shapes under
`knowledge/adapted-cases/cbc-backend-design/cbc-system-design/output-shapes/`;
the old words in them decided for the whole Backend Kit; a birth
installs each at the path a Backend Repo reads it from today.
Now: stage 5, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `output-shapes-2026-12-01`, if it has
      one, is cut from main, and nothing of the Plan Step was done on
      main (2026-12-01, cut at `1781871b`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-01, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the stack Plan Step.

**The Plan Step's own items.**

- [x] `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/shapes-lifecycle/`
      holds `understanding.md` and `rule.md`, and nothing else.
      `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/output-shapes/`
      holds the 4 Output Shapes, and nothing else.
      `delivery/container/.claude/rules/shapes-lifecycle.md` and
      `delivery/method/.claude/shapes/` are gone (decision 1)
      (2026-12-01, `d846df19`: by `find`, 2 files and 4; both old places gone).
- [x] `rule.md` differs from the Agent Rule at this Plan Step's
      opening commit only by: §3 and §4 name a Copy Change under the
      change-a-kit-copy Agent Rule, in place of the delivered-copies
      Agent Rule; §5 says an Output Shape this Backend Repo wrote is
      Knowledge on Trial, handed over at its close, the Maintainer
      Repo taking its skeleton and leaving its illustration; "this
      project" reads "this Backend Repo"; its header names
      `.claude/understanding/shapes-lifecycle.md`; its Decisions
      footer is gone. No line of it says Concept Deliverer, CBC Run
      Ask, CBC Run Reading, CBC Run or delivered-copies (decisions
      2a and 2d)
      (2026-12-01, `d846df19`: 12 lines in, 28 out from the opening; 0 lines with the five words, by `grep -c`).
- [x] Each of the 4 Output Shapes differs from its state at the
      opening commit only in its header comment: it names itself one
      of the Backend Kit's files, and its why as
      `.claude/understanding/shapes-lifecycle.md` (decision 2b)
      (2026-12-01, `d846df19`: 2 lines in, 2 out each, all in the header comment).
- [x] The change-a-kit-copy Agent Rule's `paths:` holds
      `.claude/shapes/**`, and its Adapted Understanding Text says
      nothing this makes untrue (decision 2c)
      (2026-12-01, `c85b2515`: its understanding text read, §2 already true of `.claude/shapes/`; no other text lists its paths, by `git grep`).
- [x] The shapes-lifecycle `understanding.md` names `rule.md` and
      the 4 Output Shapes where they are kept and where they land;
      its first sources name ADR-0035, ADR-0037 and ADR-0052, the
      ADRs the Agent Rule's footer cited; its open point on how a Kit
      Copy of an Output Shape changes is gone, since the Agent Rule
      now says it (decision 2a)
      (2026-12-01, `c85b2515`).
- [x] The Backend Kit's terms text,
      `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md`,
      holds entries for Invariant Slice Record Shape, Knowledge on
      Trial and Backend Repo, each searched for a collision before it
      was written. Every Defined Term the five files use has an
      entry, by script. The method glossary is unchanged
      (decision 3)
      (2026-12-01, `ba85532a`: the bold hits are the two homes and a numbered bold lead; 80 Names matched, the 30 left without an entry bold leads, plurals and labels; 140 entries, sorted).
- [x] `delivery/installs/pure-seed.md` copies `rule.md` to
      `.claude/rules/shapes-lifecycle.md`, `understanding.md` to
      `.claude/understanding/shapes-lifecycle.md`, and the 4 Output
      Shapes to `.claude/shapes/`. Its copy lines, run into a scratch
      folder, land each file there (decision 4)
      (2026-12-01, `7a5b56da`: run under `bash -e` into a scratch folder, all 6 files landed, each identical by `cmp`).
- [x] Output Shapes, in CBC backend design, answers its open
      question 1 in §3, and the question leaves: the Backend Kit's 4
      Output Shapes are CBC system design's, and reach every Backend
      Repo whatever its stack. §3 no longer points at the waiting
      files' item or the exchange manual for the split. Its header's
      first source names the Agent Rule in git (decision 5)
      (2026-12-01, `e52e2876`: its §7 gone, its question the only one; the answer names no layer 3 folder).
- [x] TODO's "Bring the Backend Kit's waiting files to Change's way"
      lists 7 Instruction Texts, without shapes-lifecycle, and each
      count in it is re-measured by `git grep`, saying how. The
      map's rows for the 5 files say where each went
      (2026-12-01, `f220ded3`: 35 lines in 21 files and 9 lines in 9 texts; the same search gives 42 in 23 and 11 in 10 at `bf20032e`).
- [x] `delivery/README.md` and `ARCHITECTURE.md` name where the
      Agent Rule and the 4 Output Shapes are kept and copied from.
      Neither says `delivery/method/` holds Output Shapes
      (2026-12-01, `f220ded3`).
- [x] No Living Text points at
      `delivery/container/.claude/rules/shapes-lifecycle.md` or
      `delivery/method/.claude/shapes/` but by a path in git, by
      `git grep`
      (2026-12-01, by `git grep`: only this gate's items, the map's row keys and pinned paths).
- [x] The layers of knowledge, in keeping knowledge, says nothing
      this move makes untrue
      (2026-12-01, `f220ded3`: §3.5 names the Output Shapes' folder as an exception, on the reviewer's word; §3 and §3.3 read, nothing else changed).
- [x] TODO's rename item lists each old word this Plan Step decided,
      as it does at the opening
      (2026-12-01: "this project", Concept Deliverer, CBC Run Ask, CBC Run Reading and the Backend Repo entry, all in `1781871b`'s list).
- [x] `CHANGELOG.md`'s Unreleased section names the move, or the
      reviewer said it needs no entry
      (2026-12-01, `f220ded3`: the method's Added entry edited).

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves
      (2026-12-01: each path in the branch's new lines, by script; 11 name an old place, a pinned path or a shell fragment, on purpose).
- [x] Every ADR a record cites exists
      (2026-12-01: ADR-0035, ADR-0037, ADR-0052 and ADR-0091).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-12-01, by `diff`).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed
      (2026-12-01, by script: 2 hits, neither about this change).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-12-01: no new title; the changed sentences read once).
- [x] Every commit on `output-shapes-2026-12-01` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-12-01: 8 before this one, the longest 62).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-12-01, by script).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-12-01: the one fact to TODO's birth item, `76b81f86`).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept
      (2026-12-01: two Ideas of TODO's rewrite item, `76b81f86`).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-12-01: nothing in it touched by this Plan Step).
- [-] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*):
      none is used.

Notes: opened 2026-12-01, the twentieth Plan Step of TODO's "Rewrite
today's Maintainer Repo into the layers model, by the map", and the
first after the rewrite resumed, whole, before the first Backend
Repo's birth. The five files: 791 lines, by `wc`. In a Backend Repo
they land at the paths they land at today, so the shipped lines that
point there keep working: 15 lines in 9 files name
`.claude/rules/shapes-lifecycle.md`, by `git grep`.
Decisions, each on the reviewer's word, before the opening:
1. the 4 Output Shapes in a folder of their own under CBC system
   design: they are the forms of its outputs, "the Output Shapes of
   CBC design's records" in the layer 2 text; not inside the
   Adapted Case's folder, whose subject is keeping knowledge, nor
   split between the two Agent Skills, since the Invariant Slice
   Entry Shape serves both;
2. what changes in the moved files:
   a. the Agent Rule: §3 and §4 take the change-a-kit-copy way; §5
      takes Change's way back, Knowledge on Trial handed over at the
      close; its header points at its understanding text where it
      lands; its footer goes, its ADRs to that text's first sources;
   b. each Output Shape's header names it one of the Backend Kit's
      files, so the change-a-kit-copy Agent Rule governs it;
   c. the change-a-kit-copy Agent Rule loads on `.claude/shapes/**`
      too: a change to an Output Shape is a Copy Change like any
      other;
   d. the old words are decided where they are met, for the whole
      Backend Kit, and listed in TODO's rename item (`1781871b`);
3. three entries in the Backend Kit's terms text: Invariant Slice
   Record Shape, missed beside the other three; Knowledge on Trial
   and Backend Repo, which the new §5 and the decided words use. The
   method glossary waits for the Defined Terms' own Plan Step.
Following from them, shown at the opening for the reviewer's word:
4. the birth copies the understanding text with the Agent Rule,
   since the Agent Rule's header points at it, as the five CBC
   Agent Skills' understanding texts are copied;
5. the layer 2 text's open question 1, how the Backend Kit's Output
   Shapes are grouped, is answered by decision 1.
Found at the opening:
- the 4 Output Shapes carry no old word, no Foundation Line and no
  Decisions footer, by `grep`; the Agent Rule has CBC Run on 5
  lines, Concept Deliverer on 5, delivered-copies on 6 and "this
  project" on 3, by `grep -c`;
- the birth does not yet copy the change-a-kit-copy Agent Rule: the
  waiting files' item brings it. Until then the Agent Rule names a
  file a birth does not deliver; the birth waits for both;
- the map's §8 rows on Output Shapes are both decided, and none lands
  with this move; TODO's items that touch Output Shapes, the
  restyle's Idea on illustrations, the examples item and the item on
  an Agent Rule on trial, are none of them due.
Stages:
1. the move, with decisions 2a, 2b and 2d;
2. the change-a-kit-copy Agent Rule's paths, and the shapes-lifecycle
   understanding text (decisions 2a and 2c);
3. the Defined Terms (decision 3);
4. the followers: the birth, the layer 2 text, `delivery/README.md`,
   `ARCHITECTURE.md`, TODO and the map, the layers text,
   `CHANGELOG.md`;
5. the close.
Noticed for other ideas:
- the Pure Seed's step 2 strips footers in `.claude/shapes`, which no
  step has made by then; under `bash -e` it stops there. For TODO's
  birth item (stage 5). Placed: the birth item's Ideas (`76b81f86`).
