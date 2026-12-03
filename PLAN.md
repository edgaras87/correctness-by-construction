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

<!-- Copied into a Plan Step when it opens, and filled in. The Backend Kit's
     form, knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/plan/playbook.md, adapted to this
     repo (ADR-0057).
     Why the form is as it is: (records, knowledge/backbone-ideas/records.md
     §4, The plan; and records, in keeping knowledge,
     knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md §3). -->

**A Plan Step is the one piece of work being done now:** a TODO item big enough for a branch. It needs no Commit Plan when
each of its stages is one commit or a few: the stages already list the
commits. A stage that takes many commits opens a Commit Plan, under the
commit-plan Agent Skill. A small item needs no Plan Step, nor does a Kit Update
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
Plan Step enters a new one, not at every commit.** A Plan Step that knows how
its work is done lists its stages in its Notes: an Agent Skill's, those of a file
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
- [ ] How the Plan Step's work is done is known: the Agent Skills and Agent Rules it uses;
      a file in `.claude/approaches-on-trial/` that covers the work;
      or the stages its Notes list from earlier work. If none, the
      Plan Step covered it (`.claude/skills/cover-new-work/SKILL.md`).

**The Plan Step's own items,** written first, from the goal alone. Ask of
the goal: "how would I check that's true?" Each answer is one item:
a fact, checkable by looking, what and not how. Together they equal
the goal. For the goal of a Plan Step that births a Backend Repo, "the Backend Repo is born from
the Backend Kit at one Kit Version", one item is "its `.claude/kit-version.md` names
one Kit Version, ours, and nothing from another repo". What a stage uses sets the order of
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
      the ideas under `knowledge/`, the Backend Kit, the concept.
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

## Step: The glossary's end  (the defined-terms, writing and one-home Agent Rules; the Foundation Check)    [~]

Goal: `docs/glossary.md` is gone: each Glossary Name still needed is a Defined Term at its home, and each other is out of use.
Now: stage 6, close. Stage 2 had no work: decision 2 keeps no Name
without a Defined Term.
Gate:

**At the opening.**

- [x] The Plan Step's branch `glossary-end-2026-12-03` is cut from main,
      and nothing of the Plan Step was done on main.
- [x] This Plan Step Gate was written before the work started (`24f8e670`).
- [x] How the Plan Step's work is done is known: the defined-terms Agent Rule
      says how a Defined Term is defined and borrowed; the one-home Agent Rule
      and the Foundation Check say how a home moves; the stages below come
      from earlier work.

**The Plan Step's own items.**

- [x] `docs/glossary.md` is gone, and no Living Text names it (`38bd8f49`,
      `8c344a33`). The two header lines of decision 3 name its last state
      in git, by design.
- [x] Each of the 44 Glossary Names at the opening is in this Plan Step's
      decisions: already a Defined Term, defined at a named home, or retired.
      29 already Defined Terms, in the Notes; 15 retired, decision 2.
- [x] Each Name kept has a definition by its bold mark, `**<Name>:**`,
      under `knowledge/` or `.claude/understanding/`: 28 of 28, by script,
      Glossary Name gone with the glossary.
- [x] No Living Text uses a retired Name. History keeps its words. By
      script, outside decision 3's places: only first-sources lines, a
      past Plan Step's title, and one quoted word (`426bd8e2`, `c8dce017`).
- [x] No Living Text uses the words "Glossary Name". By script: one
      quote of `pure-seed.md`'s step 6 in `TODO.md`.
- [x] The writing and defined-terms Agent Rules say what governs a defined
      thing in every text of this repo, and neither splits the repo into
      two sets (`61d95382`, `065e8218`).
- [x] An ADR records the glossary's end, and names each earlier ADR it
      changes: ADR-0095 (`e6cb1f85`, `7c37e612`).

**At the close.**

- [x] Every link and path in the records resolves. By script over the
      branch's added lines: four do not, each by design: two short names
      beside their full paths, `docs/glossary.md` in git, and `.claude/shapes`,
      a path `pure-seed.md` makes in a new repo.
- [x] Every ADR a record cites exists, by script over the branch's added lines.
- [x] Each pair of copies agrees, such as the worked example in the
      frame-the-system Agent Skill and in the build-the-next-slice Agent Skill.
      Neither was touched.
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed, by script and a read of each hit.
- [x] New and changed text meets `.claude/rules/writing.md`.
- [x] Every commit on `glossary-end-2026-12-03` follows the commit-messages Agent Skill.
      By script: 17 subjects before this commit, longest 57, none past 70.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*).
- [x] No commit straddles agent and project paths, by script
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed (`9e4f6e80`),
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*).
- [x] The Plan Step's lessons are written back where they came from:
      the ideas under `knowledge/`, the Backend Kit, the concept. One, a
      record's use of Defined Terms, waits in TODO for its trigger, on the
      reviewer's word (`32d27e0a`).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*).

Notes: opened 2026-12-03, on the reviewer's word, after Delivery Fill left
the glossary (`48d1c231`). Why: the glossary was to go when the last text
outside the layers model is rewritten (`.claude/understanding/writing.md`,
its header). Records such as `TODO.md` sit outside `knowledge/` for good,
so that never comes.

What the 44 Names are at the opening, by script:
- 29 are Defined Terms already, by their bold mark. Glossary Name is
  one of them, and goes with the glossary.
- 15 are not: Concept Deliverer, Newborn CBC Run, Delivery Pin,
  Delivery Note, Receipt Branch, CBC Run Reading, Record Harvest,
  CBC Run Birth, Pure Seed, CBC Run Briefing, CBC Run Hand-off,
  Container Group, Method Group, Stack Group, Foundation Line.

Stages, from the rewrite's close stage 3 and the twin sweep (devlog
2026-12-03):
1. **Decide,** each on the reviewer's word:
   - what governs a defined thing outside `knowledge/` and
     `.claude/understanding/` once the glossary goes, and how a record
     finds a definition;
   - for each of the 15: define it at a home, or retire it.
2. **Define** each kept Name at its home. The Foundation Check runs.
3. **Sweep** each retired Name out of Living Text.
4. **Change the rules:** the writing and defined-terms Agent Rules, their
   understanding texts, and the ADR. Agent files in commits of their own.
5. **Delete** `docs/glossary.md`, and fix every pointer to it.
6. **Close.**

Out of scope: the Backend Kit's own Defined Terms, in
`knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md`.

Decisions:
1. **A record uses a Defined Term, and never defines or borrows one**
   (2026-12-03, the reviewer). It writes the Defined Term exactly as its
   home defines it, and its reader finds the definition by a search for
   the bold mark (`knowledge/problem-domain-ideas/keeping-knowledge/defined-terms-in-keeping-knowledge.md` §5, *Finding a definition*).
   A thing a record needs that no text defines is defined at its home
   under `knowledge/` or `.claude/understanding/` first. The exception to
   that document's §4, *Borrowing a Defined Term*, is written in this
   repo's own Defined Terms texts in `.claude/`. Rejected: a Borrow Table
   in every record. `TODO.md` alone runs to 1442 lines, and tables that
   size go stale.
2. **All 15 Names with no Defined Term retire; none is defined**
   (2026-12-03, the reviewer). Each names a part of the old exchange
   with the CBC Runs, which are no longer born, or, Foundation Line,
   a line the "What stands on it" line replaced. Their uses outside
   history, about 49 lines, 29 of them in `TODO.md`, take plain words.
   A first-sources line that quotes a deleted manual's title keeps it.
   Rejected: defining Pure Seed and its kin under `knowledge/`, new
   knowledge for a procedure the birth deletes.
3. **Three places keep the retired Names as written** (2026-12-03,
   the reviewer):
   - `delivery/installs/pure-seed.md`, which the birth replaces;
   - `.claude/approaches-on-trial/auto-run.md`, rewritten for Backend
     Repos when its TODO item, "Give auto-run its shape as our own
     Adapted Case, for preparing a full-auto CBC Run", fires;
   - the drafts in `temp/`, none of them in force.

   The first two each take one header line pointing at the glossary's
   last state in git, written in the commit that deletes it. Rejected:
   their 69 lines in plain words now, work done twice.
4. **Writing rule 9 keeps only how a defined thing is used**
   (2026-12-03, the reviewer). Every text writes it by its Defined
   Term, exactly as its home defines it; a numbered thing, a label
   inside its owner and a path are written as before. How a Defined
   Term is made, its mark included, is the defined-terms Agent Rule's
   alone. The hyphen count goes, and stays an open question for
   Defined Terms (`.claude/understanding/defined-terms.md` §6, *Open questions*, question 1).
   Rejected: rule 9 keeping the mark too, the same rules in two places.
   ADR-0095 records decisions 1 to 4 (`e6cb1f85`).

Noticed for other ideas:
- the Conversation Memory trial, TODO's "Judge the Conversation Memory
  trial": its line "it reaches CBC Runs with the records and working
  arrangement each receives" names a way no repo is born by now. Only
  its words changed (`426bd8e2`).
