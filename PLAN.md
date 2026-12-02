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

## Step: Write New knowledge, and retire the trial words  (the commit-messages Agent Skill)    [~]

Goal: the idea of writing new knowledge stands in the layers, as New
knowledge, a Backbone Idea with a Problem Domain Idea in each Problem
Domain, and its Adapted Cases are cover-new-work, ours and the
Backend Kit's. The approach-drafting and approach-evaluation
Approaches on Trial are gone, and so are the Names Approach on Trial,
Approach on Trial Stage and Knowledge on Trial, where decisions 4 and
9 say.
Now: stage 5, the Backend Kit's cover-new-work.
Gate:

**At the opening.**

- [x] The Plan Step's branch `new-knowledge-2026-12-02`, if it has
      one, is cut from main, and nothing of the Plan Step was done on
      main (2026-12-02, cut at `0b5171de`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-02, in the opening commit, `25bc4205`).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the visual-comparison manual's rewrite and the
      playbook's Plan Step (2026-12-02).

**The Plan Step's own items.**

- [ ] `knowledge/backbone-ideas/new-knowledge.md` stands, with its row
      in §3.1's table of the layers document in keeping knowledge. It
      says when a new text is written, how its way is found and chosen,
      what it holds, and which layer it starts in. It points at Change
      for how knowledge enters and moves, and retells none of it
      (`knowledge/backbone-ideas/change.md` §3, *How the layers fill*,
      and §4, *The arrows*). It holds what decisions 1 and 7 take from
      approach-drafting, approach-evaluation and Knowledge on Trial.
      Its header names its first sources: both Approaches on Trial in
      git at the last commit before they go (decision 12).
- [ ] New knowledge has a Problem Domain Idea in each Problem Domain,
      each with its row in §3.2.1's or §3.2.2's table of the same
      document. Keeping knowledge's says the Maintainer Repo writes
      new knowledge into the layer it holds for, its own Adapted Cases
      at layer 4. CBC backend design's says a Backend Repo writes its
      own Adapted Case, an understanding text with its Instruction
      Texts, at layer 4, kept in the Backend Repo. Both say the
      Maintainer Repo finds a Backend Repo's own new text at reading,
      and point at Change, in keeping knowledge §5, question 5, which
      keeps its trigger.
- [ ] Agent files names New knowledge where it pointed at "the idea of
      trying a new way of working", and its table of agent files lists
      no kind for ways of working not yet proven; nor does agent files,
      in CBC backend design.
- [ ] The Backend Kit's cover-new-work Adapted Case stands at
      `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/cover-new-work/`:
      `SKILL.md` and `understanding.md`, written from New knowledge, in
      CBC backend design. It has no hand-over step. Its landing path,
      `.claude/skills/cover-new-work/`, is under change-a-kit-copy's
      `paths:`. `delivery/container/.claude/approaches-on-trial/` is
      gone (decisions 5 and 6).
- [ ] `kit-files.md` lists cover-new-work's two files and not
      approach-drafting, none missed and none extra, by script against
      `git ls-files`. The Tool Binding's understanding text lists no
      `.claude/approaches-on-trial/` for a Backend Repo.
- [ ] `delivery/installs/pure-seed.md` names no
      `.claude/approaches-on-trial`, and copies cover-new-work as the
      other Agent Skills of layer 3. Run whole into a scratch folder:
      each seed commit made, each copied file identical to its source,
      and no `.claude/approaches-on-trial/` in the new repo.
- [ ] Our cover-new-work Adapted Case stands at
      `.claude/skills/cover-new-work/SKILL.md` and
      `.claude/understanding/cover-new-work.md`, written from New
      knowledge, in keeping knowledge, borrowing its Defined Terms as
      the defined-terms Agent Rule says. `approach-drafting.md` and
      `approach-evaluation.md` are gone from
      `.claude/approaches-on-trial/` (decisions 5 and 7).
- [ ] Knowledge on Trial has no definition. By `git grep`, it stands on
      no line outside history, the two drafts in `temp/common-ground/`,
      and the map's rows of history. Change's rules are unchanged; its
      open question 5 asks about a Backend Repo's own new text, found
      at reading, with its trigger as it was (decision 9).
- [ ] By `git grep`, "Approach on Trial" stands only in history, `temp/`,
      the Backend Kit's files the rename pass changes, `delivery/`'s
      glossaries and README, and `docs/models/idea-to-output.md`
      (decision 4). The rename item lists the Backend Kit's lines left.
- [ ] The other four files in `.claude/approaches-on-trial/` stay, with
      no "**On trial.**" mark, and point at cover-new-work where they
      pointed at approach-drafting. The two TODO items that evaluated
      auto-run and idea-reread each give it its shape as our own
      Adapted Case, at its trigger as it was (decision 8).
- [ ] Our Plan Step Form and the playbook's point at cover-new-work for
      work no Agent Skill or Agent Rule covers, and their closes hold
      no hand-over of an Approach on Trial.
- [ ] `docs/glossary.md` lists no Approach on Trial or Approach on
      Trial Stage, and the writing Agent Rule's Borrow Table and
      rule 10 name neither.
- [ ] The map's §8 row on the approach-drafting Approach on Trial, and
      its rows for approach-drafting and approach-evaluation, say
      where each part landed.
- [ ] The rewrite item holds an Idea: at the rewrite's close, its Ideas
      on writing new ideas into the layers are weighed for New
      knowledge, in keeping knowledge (decision 10).
- [ ] ADR-0092 records the decisions and the ways weighed. It
      supersedes ADR-0058 and ADR-0069 decision 2, and each says so in
      its Status. `CHANGELOG.md` is unchanged (ADR-0039).

**Known already.** The commit-messages Agent Skill has no *Gates*
section; the own items stand alone.

**At the close.**

- [ ] Every link and path in the records resolves.
- [ ] Every ADR a record cites exists.
- [ ] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill.
- [ ] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed.
- [ ] New and changed text meets `.claude/rules/writing.md`.
- [ ] Every commit on `new-knowledge-2026-12-02` follows the commit-messages Agent Skill.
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

Notes: opened 2026-12-02, a Plan Step of TODO's "Rewrite today's
Maintainer Repo into the layers model, by the map", chosen by the
reviewer: the approach-drafting Approach on Trial, whose idea is
written nowhere yet. The TODO item stays: it is the whole rewrite.
Decisions, each on the reviewer's word, before the opening:
1. the frame: one idea, writing new knowledge, a Backbone Idea with a
   Problem Domain Idea in each Problem Domain, written from what is
   useful in approach-drafting, approach-evaluation and Knowledge on
   Trial; both trial words go at the end. In the Maintainer Repo it
   writes into the layers; in a Backend Repo, its own Adapted Case at
   layer 4. Change keeps its rules: it points nowhere new, and its
   open question 5 keeps its trigger. Weighed, in this order: a
   Backbone Idea of trying a new way of working, the map's plan
   (`temp/rewrite-map.md` §10); a trial's life written into Change;
   an idea named Knowledge on Trial, its definition moved into it;
   trials judged by an Agent Skill of their own. A trial adds nothing
   the layers do not give: Change's arrows *fit* and *lesson* already
   correct and raise every text, and approach-evaluation's 3
   evaluations each ended "kept on trial", none placed;
2. the name: New knowledge, `knowledge/backbone-ideas/new-knowledge.md`,
   and its Problem Domain Ideas `new-knowledge-in-keeping-knowledge.md`
   and `new-knowledge-in-cbc-backend-design.md`, by the layers' naming
   rule. "New knowledge" stood on 6 lines of Living Text, by
   `git grep`, all in this sense. Weighed: "Writing new knowledge",
   since "Writing" stood on 149 lines at the writing manual's Plan
   Step; an idea is a noun;
3. Approach on Trial and Approach on Trial Stage go: one thing, one
   Name (`knowledge/backbone-ideas/defined-terms.md` §3, *One meaning
   per Defined Term*). Weighed: kept as a narrower Name, which breaks
   the mark, since it does not carry Knowledge on Trial whole;
4. where the old Name changes: our own files now, 39 lines by
   `git grep`; the two Approaches on Trial go with their 50; the
   Backend Kit's files at the rename pass, but a line this Plan Step
   touches for a pointer; `delivery/`'s glossaries and README, and
   `docs/models/idea-to-output.md`, with their own Plan Steps, the
   glossaries next in the order and the model under QUESTION-5;
5. the Adapted Cases are cover-new-work, an Agent Skill with its
   understanding text on each side: its moment is an action, work
   beginning that no Agent Skill or Agent Rule covers. Weighed:
   writing-new-knowledge and write-new-knowledge, which share the
   idea's name (`knowledge/backbone-ideas/agent-files.md` §7, *Agent
   Skills and Agent Rules*); write-the-missing-text; start-new-work,
   whose moment is every work; draft-first-time-work, an old name;
6. the Backend Kit's side moves now: the same text as ours, its landing
   path comes under change-a-kit-copy's `paths:`, one of the 11
   shipped files outside them, and it has no hand-over, since the
   Maintainer Repo finds a Backend Repo's own text at reading;
7. approach-evaluation goes now. Two parts go to New knowledge: an
   existing home is looked for first, and each piece is placed by its
   subject. Judging, endings, the survey and rewording are Change's;
   the trial's life, seats, the Delivery Note and the questions on
   manuals and one convention are not needed;
8. the other four files in `.claude/approaches-on-trial/`, refinement,
   auto-run, idea-reread and model-placing, stay, each our own
   Adapted Case not yet in its shape; only their lines naming the old
   Name, their "**On trial.**" marks and their pointers change. The
   folder keeps its name until it empties. The two TODO items
   "Evaluate the auto-run Approach on Trial" and "Evaluate the
   idea-reread Approach on Trial" each become giving it its shape,
   triggers kept; refinement has its own row in the map, and
   model-placing goes under QUESTION-5;
9. Knowledge on Trial retires, its definition deleted, which replaces
   decision 2's first form, its definition moved into an idea named
   for it. Its lines change now, since their meaning changes, the
   Backend Kit's two among them: 17 in 6 texts at layers 1 and 2, 6 in
   our understanding texts and `TODO.md`, and 2 in the Backend Kit's
   Defined Terms and shapes-lifecycle Agent Rule, by `git grep`. The
   16 in the two drafts in `temp/common-ground/` stay: input, read for
   ideas; the problem file's Borrow Table keeps one row pointing at the
   definition gone. "On trial" as plain English stays, such as the
   Mermaid trial and Conversation Memory's;
10. the rewrite item's 37 Ideas are not sorted here: one Idea on the
    item weighs those on writing new ideas at the rewrite's close;
11. the map's §8 row is answered: no convention, the idea New
    knowledge and its Adapted Cases cover-new-work. ADR-0092 records
    it, superseding ADR-0058 and ADR-0069 decision 2. No `CHANGELOG.md`
    entry: the concept does not change (ADR-0039);
12. the use notes, 6 in approach-drafting and 5 in approach-evaluation,
    stay in git: New knowledge's header names the two files at the
    last commit before they go.
Its stages:
1. the opening;
2. New knowledge, the Backbone Idea, with its row; agent files' row and
   pointer, and agent files, in CBC backend design;
3. the two Problem Domain Ideas, with their rows;
4. Knowledge on Trial retires: the texts under `knowledge/`, then our
   understanding texts, an agent commit;
5. the Backend Kit's cover-new-work: its two files, the `delivery/`
   copy gone, `kit-files.md`, the Tool Binding's row, the Pure Seed,
   and its whole run;
6. our cover-new-work, an agent commit: its two files, and both
   Approaches on Trial gone;
7. the followers: the old Name in our own files, split into agent and
   project commits; the "**On trial.**" marks; the Plan Step Forms;
   the glossary; the writing Agent Rule; the two TODO items, the
   rewrite item's Idea and the map's rows;
8. ADR-0092, and the Status of ADR-0058 and ADR-0069;
9. the close.
Noticed for other ideas: none yet.
