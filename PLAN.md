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
 reviewer signs and when; the ADRs and devlog entries behind it>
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
      and nothing of the Plan Step was done on main except a CBC Run Reading's
      read, which comes before the branch
      (`.claude/rules/working-a-reading.md`, step 1).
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

## Step: Reread the Problem Domain Ideas  (the commit-messages Agent Skill)    [~]

Goal: each of the 21 Problem Domain Ideas under
`knowledge/problem-domain-ideas/` holds its Problem Domain's
understanding of its Backbone Idea: what holds there and differs
from the other Problem Domain, under its own subject, each limit set
by a source, a lived case only as the reason for a line, in its
header's first sources
(`knowledge/backbone-ideas/layers-of-knowledge.md` §3.2, *The Problem Domain layer*).
Now: stage 12, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `problem-domain-ideas-2026-11-28`, if it has one, is cut
      from main, and nothing of the Plan Step was done on main
      (`.claude/rules/working-a-reading.md`, step 1)
      (2026-11-28, cut at `a488a0f5`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-11-28, in the Plan Step's opening commit, `389a337f`).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list; no Approach on Trial drafted or used (2026-11-28).

**The Plan Step's own items.**

- [x] Each of the 11 Backbone Ideas with a Problem Domain Idea was
      read with its Problem Domain Ideas, side by side, each whole.
      Each section was asked the four questions in the Notes, and
      every finding is listed under its Backbone Idea in
      `temp/problem-domain-reread.md`, with its file, section and
      quote, before that Backbone Idea's fixes (2026-11-28: each
      stage's findings committed before its fixes, `703af7c7`,
      `cb50899e`, `09949215`, `bd011e75`, `09135ff3`, `11d9d51d`,
      `c2d27c74`, `1e697244`, `f352c627`, `e4987ec9`, `00982f89`;
      the file's last state in git at `3a300a65`).
- [x] Each finding has an ending, on the reviewer's word: fixed, moved
      to another idea, raised to the Backbone Idea, stands, or a TODO
      item. A fix, a move or a raise names its commit; a finding that
      stands names why (2026-11-28: 29 findings, by script, J1 being
      G6's move, each ended in the findings file: fixed in `ca468116`, `b997531b`, `c658a068`,
      `d10a6b6b`, `252a53aa`, `87749544`, `c263b570`, `8111feb8`,
      `458a0b9b`, `661a3e3e` and `84982dfb`; G2 stands, left to the
      map; G1 a TODO item, in `b997531b`; records found nothing).
- [x] By script, no body line of the 21 holds a date, a CBC Run
      number, a Round or a count of commits, outside a finding whose
      ending says it stands. The pattern is stated in the commit that
      ticks this; at the opening it finds 14 lines in 8 files
      (2026-11-28, by script: 0 lines in 0 files).
- [x] Visual comparison's case of 2026-09-18 and how an agent works'
      *What the work showed* were weighed again beside the decisions
      that placed them, and the reviewer's verdict on each is named
      (2026-11-28: H0, reopened twice at the reviewer's questions,
      moved to the Backbone Idea's header, `c658a068`; O1, decision A
      of the visual-comparison manual's Plan Step weighed again,
      moved the same way, `84982dfb`).
- [x] Each part moved to another idea, or raised to a Backbone Idea,
      stands under that idea's subject, and every Fact Reference to its
      old section names its new home
      (`knowledge/backbone-ideas/one-home.md` §5, *When a home moves*)
      (2026-11-28: by grep in each fix commit; two pointers missed in
      `c658a068`, fixed in `d10a6b6b`; the agent followers
      `94d2b4b9`, `9c6f0341` and `5294d4b1`).
- [x] Each changed idea's Change Walk ran: each Adapted Case its
      header lists under *What stands on it* was re-read, and each
      Adapted Understanding Text that changed with it names its commit
      (`knowledge/problem-domain-ideas/keeping-knowledge/one-home-in-keeping-knowledge.md` §4, *The Change Walk*)
      (2026-11-28: each fix commit's body names its walk; changed with
      it, `.claude/understanding/commit-messages.md` in `94d2b4b9` and
      `5294d4b1`, `.claude/understanding/claude-code-tool-binding.md`
      in `9c6f0341`, and the Backend Kit's one-home understanding text
      in `661a3e3e`).
- [x] At the close, the walk for joining facts ran, its second try:
      each idea this Plan Step changed was asked, against every row
      of the layers document's §3.1 and §3.2 in keeping knowledge,
      whether it touches that idea, brings it a rule, or needs an
      opening for it. Each touch is placed or left as a TODO item,
      and the counts are named (TODO's "Decide where a fact that joins
      two ideas lives, and how a Plan Step finds the other ideas its
      work touches", its Ideas) (2026-11-28: 34 rows read against the
      10 ideas changed, records the one unchanged; 6 touches, 5
      placed in the fix commits, and 1, where a lived case goes, held
      as a lesson in TODO, `3a300a65`).

**Known already.** The commit-messages Agent Skill has no *Gates*
section; the own items stand alone.

**At the close.**

- [x] Every link and path in the records resolves (2026-11-28, by
      script over the lines added: each resolves, or names a deleted
      text with its last state in git).
- [x] Every ADR a record cites exists (2026-11-28, by script over the
      lines added).
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill
      (2026-11-28: the worked example untouched; the Change twins and
      the repo hygiene twin name their owners, `87749544`, `c263b570`).
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed (2026-11-28, by script:
      only standing phrases, titles and the findings file, gone).
- [x] New and changed text meets `.claude/rules/writing.md`
      (2026-11-28: each changed sentence re-read; the 2 new titles, 22
      and 17 characters, by script).
- [x] Every commit on `problem-domain-ideas-2026-11-28` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*)
      (2026-11-28, by script: 31 subjects with this one, longest 55,
      none past 70).
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*)
      (2026-11-28, by script: none).
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept (2026-11-28: held in
      TODO, since no convention changes before the rewrite (ADR-0089):
      two Ideas of the rewrite item, `3a300a65`; the way of checking
      as an Approach on Trial to draft, `4914c816`).
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)
      (2026-11-28: read; no line changed, each passes).
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*)
      (2026-11-28: none drafted or used).

Notes:
- Opened 2026-11-28, from TODO's "Read each Problem Domain Idea the
  rewrite wrote for what holds in its Problem Domain", its trigger
  the commit-plan manual's Plan Step closed. The item leaves TODO in
  this Plan Step's opening commit, since it became this Plan Step.
  Its story: devlog 2026-11-28, the commit-plan manual's Plan Step,
  decision C.
- Scope, on the reviewer's word: all 21, Change and the layers of
  knowledge too, though both were written before the rewrite.
- Read light, on the reviewer's word: the agent reads all 1,788 lines
  itself, with no delegations and no Refinement Round.
- Read idea by idea, on the reviewer's word: a pair read side by side
  shows what truly differs, and one Backbone Idea's findings are
  decided before the next is read.
- The four questions, asked of each section:
  1. is it understanding of what holds, or an account of what
     happened;
  2. does it hold what differs in this Problem Domain, not what holds
     in both;
  3. is its subject this idea's;
  4. does a source set each limit it states.
- The measure is the layers Backbone Idea's §3.2 and decision C of
  the commit-plan manual's Plan Step; commit sets' pair is the
  worked example, checked first, not the rule.
- Writing rules apply to text rewritten, by the closing item; no
  writing pass over unchanged text.
- Added at stage 2, on the reviewer's word: the own item on the walk
  for joining facts. TODO's item on joining facts sets its second try
  at "the next Plan Step's close", which is this one; the gate written
  at the opening missed it. Last session's devlog entry had put the
  try at the rewrite's next Plan Step instead.
- Its stages, one per Backbone Idea, each read, decided, then fixed
  with its Change Walk, in one commit or an agent follower for
  `.claude/understanding/`:
  1. commit sets;
  2. the layers of knowledge;
  3. how an agent works;
  4. Defined Terms;
  5. Change;
  6. repo hygiene;
  7. records;
  8. agent files;
  9. commit messages;
  10. one home;
  11. visual comparison;
  12. the close: `temp/problem-domain-reread.md` goes, its last state
      in git, and the closing items by script.
