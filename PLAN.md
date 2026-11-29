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

## Step: Rewrite the conventions manual into the layers  (the commit-messages Agent Skill)    [~]

Goal: every part of the conventions manual, `docs/conventions/conventions/`,
and of the Idea-to-Output Model's §6 is held by a text of the layers,
or was judged not needed; what no text held lands in agent files; the
manual, the convention-manual Agent Rule and the conventions index are
gone.
Now: stage 6, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `conventions-2026-11-29`, if it has one, is
      cut from main, and nothing of the Plan Step was done on main
      (2026-11-29, cut at `ab9c2950`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-11-29, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the map, `temp/rewrite-map.md` §9, *Every text*, and
      §10, *Shared questions*, and from the exchange manual's Plan Step.

**The Plan Step's own items.**

- [x] Agent files holds the facts the part check found in no text of
      the layers (decision A)
      (`knowledge/backbone-ideas/agent-files.md` §7, *Agent Skills and
      Agent Rules*):
      - ~~a rule is one sentence, in the imperative~~ (struck at stage
        1, decision C: 29 of our 49 numbered rules go on after the
        bold lead, and one home §7 already says a rule explains
        nothing);
      - ~~a worked example in a code block is exempt~~ (struck at
        stage 1, decision C: it qualified the line above);
      - ~~what a rule is not is said only when a project lived the
        misreading~~ (struck at stage 1, decision C: no record of its
        case, and plain writing cuts what adds nothing);
      - a rule may be broken, with the reason written down; ~~a rule
        broken with no reason and no harm asked for nothing a project
        needs, a lesson by Change's arrow *lesson*~~ (the second half
        struck at stage 1, decision C: never seen, and Change's arrow
        *fit* takes a rule that does not fit);
      - ~~an Agent Skill's trigger says when to read it, never what its
        rule is~~ (struck at stage 1, decision C: all 6 of our Agent
        Skills say what, then when);
      - Agent Skill Stages: the heading, the numbering, and why not
        "Step";
      - a name is grepped before it is given, an Agent Skill is named
        by its act, a verb, ~~and a file is written with its kind in
        text~~ (struck at stage 1, decision C: the writing Agent Rule's
        rule 6 says it).
      No section of agent files is renumbered (2026-11-29, stage 1's
      commit: four facts, in §7's last three paragraphs and **Rules**).
- [x] Agent Skill Stage is a Defined Term in agent files §1, by the
      defined-terms Agent Rule, and agent files' Problem Domain Ideas
      still point at it and retell nothing (2026-11-29, stage 1's
      commit; neither Problem Domain Idea speaks of stages or names).
- [x] Each part of the manual's §1 and §3, and of the Idea-to-Output
      Model's §6, ends as the part check found it, and the commit that
      ends it names where: in agent files, held already by a text of
      the layers, or judged not needed. §3's last step, the birth entry
      in a Backend Repo's Decisions Log, is checked against TODO's
      "Write the birth Agent Skill while the first Backend Repo is
      born" (the exchange manual's Plan Step, decision F, for Change as
      the main text) (2026-11-29, stage 1's commit; the birth entry
      waits with the Backend Kit's Decisions Log stub).
- [x] The manual's §2 and its own sections go by QUESTION-4
      (`temp/rewrite-map.md` §10, *Shared questions*) (2026-11-29,
      stage 4's commit).
- [x] The Foundation Line stays only in the 6 shipped files that wait.
      TODO's "Bring the Backend Kit's waiting files to Change's way"
      says their line goes then. TODO's "Decide how texts are checked
      to stay true after the rewrite" gains the Idea: whether a text
      names what it stands on in a field a script reads, such as the
      Foundation Line, or in its header comment (decision B).
      At stage 2, on the reviewer's word: the waiting-files item says
      the delivered-copies Agent Rule's line goes then, and that the
      method's and the stack's 5 lose theirs when they take their place,
      by the item that splits the concept, since a birth before it
      copies them as they are. Ticked once the convention-manual Agent
      Rule and the manual are gone, the last others that carry one
      (2026-11-29, ticked at the close: a grep for `foundation:` finds
      the 6 alone, after `b777c6f3` and `82649259`).
- [x] The Foundation Check Agent Rule's step 1 lists only files that
      still carry a Foundation Line: `.claude/skills/`, `.claude/rules/`
      and the manuals leave. Its Adapted Understanding Text agrees
      (2026-11-29, `82649259`; its §4 already said it, and took only
      its pin).
- [x] The Idea-to-Output Model's §6 points at agent files, and its
      header no longer lists §6 as waiting. The model stays, for §1 to
      §3.1 and §5 (2026-11-29, stage 4's commit).
- [x] The convention-manual Agent Rule is gone, with an entry in
      `.claude/decisions.md` (2026-11-29, `82649259`).
- [x] The conventions index, `docs/conventions/README.md`, is gone, and
      `ARCHITECTURE.md` §1.2, *The conventions*, says what stands now
      (2026-11-29, stage 4's commit: the ideas of the layers, its
      number and title kept).
- [x] TODO's four items on the manual, the index and the model's §6
      are each reworded, or leave, with why in the commit: "Make the
      conventions index a full Local Map", "Choose whether a manual is
      called a concept", "Write an Agent Rule that writes an Agent
      Skill or Agent Rule from its convention", and "Read text for its
      level in the chain, the Levels Finding Kind, both ways across
      each boundary" (2026-11-29, stage 2's commit: the first three
      leave, the fourth is reworded for the layers; the Local Map
      item's governs sweep moves to the checks item).
- [x] Each Glossary Name whose home is the manual points at its new
      home, or at the manual's last state in git while a text still
      uses it (`docs/glossary.md`, its header comment; QUESTION-2):
      Convention Seat, Convention Manual, Foundation Line, Agent Skill
      Stage, and the Agent Skill entry's pointer on naming (2026-11-29,
      `5b0df8dc`; Convention Manual gone in stage 4's commit, since no
      Living Text uses it once the manual and its form's Agent Rule go).
- [x] Each part the map's §9 lists for the manual, the convention-manual
      Agent Rule and the index has landed, or was judged not needed,
      and the commit that ends it names where. QUESTION-5 and
      QUESTION-7 no longer plan a new idea of how instructions are
      written for an agent (decision A) (2026-11-29, stage 4's commit;
      the Agent Rule's file goes in the agent commit after it).
- [x] The manual is gone, and every Living Text that named its path,
      sections or name names where each part now stands
      (`knowledge/backbone-ideas/one-home.md` §5, *When a home moves*)
      (2026-11-29, `b777c6f3` and `82649259`; a grep finds the path only
      in history, the map's rows, this Plan Step, and lines pinned to
      git at `a72724c0`).

**Known already.** The commit-messages Agent Skill has no *Gates*
section; the own items stand alone.

**At the close.**

- [x] Every link and path in the records resolves (2026-11-29, by
      script over the branch's added lines: all resolve but the files
      that went, each pinned to git or said to be deleted).
- [x] Every ADR a record cites exists (2026-11-29, by script over
      the branch's added lines).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-11-29, `cmp`: identical).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed (2026-11-29, by grep over
      the added lines: one hit, `ARCHITECTURE.md`'s "now the ideas of
      the layers", true).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-11-29, read as each commit was staged).
- [x] Every commit on `conventions-2026-11-29` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-11-29, 7 subjects before this commit, the longest 50).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-11-29, by script over the branch).
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*)
      (2026-11-29, one, placed: the refinement's own open question on
      its order holds it).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept (2026-11-29, two Ideas of
      TODO's rewrite item, in this commit).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-11-29, no line names the manual or the index; each passes).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*).
      None is planned: the idea reread opens when a Plan Step writes a
      Problem Domain Idea, and this one writes none (2026-11-29, none
      used).

Notes: opened 2026-11-29, the last manual: 371 lines, with the
convention-manual Agent Rule, 102 lines, and the conventions index,
51 lines. 46 lines in 18 Living Text files name the manual, 12 of
them in the two files that go.
The part check, run before this opening: of the manual's §1 and §3,
the Idea-to-Output Model's §6 and the Agent Model's §9, in git at
`bd6941d6`, seven facts are in no text of the layers. The rest:
- held already: §1's three kinds and our own files, agent files §1
  and §7, records §13; the Master Copy, Change, in keeping knowledge;
  a rule explains nothing, one home §7; a decision in a footer, one
  home §6; a Fact Reference, one home, in keeping knowledge §2; §3's
  steps, Change §3, layers §3.4, layers in keeping knowledge §3.5,
  records, commit messages §4 and agent files §8; the Agent Model's
  §9, which file carries a rule, agent files §7 and how an agent works
  §7;
- going: §2 and the manual's own sections, by QUESTION-4; §1.3's list
  of the kinds that carry no Foundation Line; §1.5's three shared
  names, whose manuals are gone; §3's index step, CHANGELOG line and
  "no Plan Step";
- not needed, on the reviewer's word: the Agent Model's §9, "no field
  in a file names a channel": a file's kind and place give its
  channel, and nobody proposed such a field;
- not needed, on the reviewer's word at stage 1: §1.2's "`name`
  equals the folder's name", the tool's own rule, whose path the Tool
  Binding gives; the Idea-to-Output Model's §6.3, a convention against
  the concept, since no convention is left, and the concept's half is
  the model's §5 and QUESTION-3;
- not needed: §3's last step, the birth entry, which sits in the
  Backend Kit's Decisions Log stub and waits with TODO's "Bring the
  Backend Kit's waiting files to Change's way".
Decisions, each on the reviewer's word:
- A: no new idea. The map planned one, how instructions are written
  for an agent (QUESTION-5 and QUESTION-7). The seven facts are about
  what goes in an Agent Skill or Agent Rule, and the rules in them,
  which is agent files' subject: a new idea would point back at agent
  files §7 for nearly everything, and two texts on one subject can
  drift. Two of the seven are in on the reviewer's word: what a rule
  is not, said only when lived; and what a rule asserts. A first
  opening, `5781c1fa`, planned the new idea, and was reset.
- B: the Foundation Line is not brought into the layers by this
  rewrite. One home §7 already says a text names what it stands on,
  and fixes no form. Whether the line comes back, as a field a script
  reads, is left to TODO's checks item; nothing here rules it out.
- C, at stage 1: each of the seven facts was measured against our own
  Agent Skills and Agent Rules before it was written. Four stand,
  each true of our files and needed: a rule may be broken with a
  reason; Agent Skill Stages; a name searched for first; a new Agent
  Skill named by a verb, which every Agent Skill since the rule,
  3 of 3, follows. The rest are struck in the gate item, each with
  why. Of the two facts decision A took in on the reviewer's word, it
  undoes one, what a rule is not, and half of the other, the test of
  what a rule asserts, which was never seen.
  The 3 noun names of ours stay; TODO's "Consider renaming our three
  noun-named Agent Skills" weighs them.
Not a decision: the glossary's Names follow its header comment and
QUESTION-2.
Stages, reordered at stage 3 on the reviewer's word, so that the
Foundation Check's step 1 and the convention-manual Agent Rule change
only once the manual is gone:
1. the missing facts into agent files, and the part check's endings;
2. TODO's four items and two Ideas;
3. the glossary;
4. the manual and the index go; the project's pointers,
   `ARCHITECTURE.md`, the Idea-to-Output Model and the map follow;
5. the agent files follow: the convention-manual Agent Rule goes, the
   Foundation Check's step 1, every pointer in `.claude/`, the
   decisions log;
6. the close.
Noticed for other ideas:
- the refinement's Refinement Layers name the manuals, all gone now
  (`.claude/approaches-on-trial/refinement.md` §2.2, *List the files*):
  placed, since its §3's "whether the order holds" opens at the next
  refinement; layer 1 says so, from `82649259`.
