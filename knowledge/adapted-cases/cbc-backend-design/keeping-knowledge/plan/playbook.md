<!--
What it is: the playbook, the Plan Steps every Backend Repo starts from, from the first to the last, and the Plan Step Form they keep. It is never shipped as a file: at birth the Pure Seed copies it from The Plan Step Form down into a Backend Repo's PLAN.md, and this header stays here.
What it stands on: knowledge/problem-domain-ideas/cbc-backend-design/records-in-cbc-backend-design.md §4, The playbook.
What stands on it: delivery/installs/pure-seed.md, which fills a Backend Repo's plan from it; and each Backend Repo's PLAN.md, whose "Steps from:" comment names the Kit Version its Plan Steps came at.
How it is edited: each lesson a Backend Repo's retrospective sends lands here, this file its one copy (ADR-0007), as one of three: a changed Plan Step Gate, a new Plan Step, or a line under a Plan Step's Known already. CBC Framing's and Release's lessons go in this playbook's own copies of those Plan Steps.
Its story: the devlog and this file's git log: the parent it replaced (ADR-0016), and the CBC Runs its Plan Steps were harvested from (ADR-0011).
-->

# Playbook: CBC Run — pure

## The Plan Step Form

<!-- Copied into a Plan Step when it opens, and filled in. Copied, never
     shared: each Plan Step ticks its own items, so one checkbox cannot
     serve every Plan Step.
     Why the form is as it is: records, in CBC backend design, kept
     in the Maintainer Repo. -->

```markdown
## Step <n>: <title>  (<the Agent Skill or Approach on Trial it runs, if any>)    [ ]

Goal: <one sentence: what is true when this Plan Step is done>
Now: <where the Plan Step stands, one line>
Gate:
<the opening items below, filled in>
<this Plan Step's own items, asked of the goal>
<the closing items below, filled in>
Notes: <opened <date>; its stages, if it runs no Agent Skill; what the
 reviewer signs and when; what the Plan Step takes from the Plan Steps before
 it; the ADRs and devlog entries behind it>
```

**The Now line names the stage the Plan Step is in, and changes when
it enters a new one, not at every commit.** A Plan Step that runs
an Agent Skill uses its Agent Skill Stages, and one that runs an
Approach on Trial uses its Approach on Trial Stages. A Plan Step with
neither splits its work into a few stages when it opens, and lists
them in its Notes.
Two examples:

- the order service's first Invariant Slice, which runs the cbc-slice Agent Skill: "Now:
  Stage 2, the plan. Specification signed 2026-11-01."
- Step 2, which runs no Agent Skill, its Notes listing name, description
  and remote: "Now: the description. Name chosen 2026-11-03."

**A Plan Step needs no Commit Plan when each of its stages is one
commit or a few:** the stages already list the commits. Open a Commit
Plan only for a stage that takes many commits, under the commit-plan
Agent Skill. Inside a Commit Plan, it and the branch's log show where
the work is.

**The Plan Step Gate is written when the Plan Step opens, before any
of its work.** A Plan Step Gate written at the close describes what happened. It
does not set a standard the work was held to.

**At the opening.** Cheap now, impossible later: work done before
the branch is cut is not on it.

- [ ] The Plan Step's branch `<branch>` is cut from main, and the Plan Step
      has not been worked anywhere else.
- [ ] This Plan Step Gate was written before the work started.
- [ ] The Plan Step's Work Approach is known: the Agent Skill it runs; an Approach
      on Trial in `.claude/approaches-on-trial/` that covers the
      work; or stages from earlier work, listed in its Notes. If none,
      the Plan Step drafted one
      (`.claude/approaches-on-trial/approach-drafting.md`).

**The Plan Step's own items.** Ask of the goal: "how would I check that's
true?" Each answer is one item: a fact, checkable by looking, what
and not how. Together they equal the goal. For the order service's
goal "a retried order never makes a second order", one item is
"three submissions with key k-42 leave one order, and all three get
its answer". "The build stage done" is not an item. The named Agent Skill
sets the order of work, and its Agent Skill Stages are not copied
into the Plan Step Gate. An item is ticked when it comes true, whenever that is.

**Lists written ahead.** These Plan Steps were copied from a
playbook, the one PLAN's "Steps from:" comment names. Items the
playbook already knows a Plan Step needs, whatever its goal, are
listed under the Plan Step's Known already. They join its own items
when the Plan Step Gate is written. Questions for one CBC Run alone
come in its CBC Run Hand-off, never here.

**At the close.**

- [ ] What the Plan Step produced is read against each Output Shape in
      `.claude/shapes/` that governs it, and every difference is
      settled. Where none governs, one line says so.
- [ ] Every link and path in the records resolves; every ADR,
      Invariant Slice and Enemy Collision Kill a record cites exists; each pair of copies
      agrees, such as the version in the build file and in
      CHANGELOG.
- [ ] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed.
- [ ] New and changed text reads to `.claude/rules/writing.md`.
- [ ] Every commit on `<branch>` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (the Concept Deliverer's knowledge/backbone-ideas/commit-messages.md
      §3, *The subject*).
- [ ] No commit straddles agent and project paths
      (`.claude/skills/commit-messages/SKILL.md`, *The agent's own files*).
- [ ] No implementation file is older than the decision it
      realizes: the log reads decision, then code.
- [ ] Each Copy Change made in the Plan Step is decided by the
      human: kept, edited or reversed, its Change Record with it.
      Where none was made, one line says so
      (`.claude/rules/change-a-kit-copy.md`, rule 7).
- [ ] The Plan Step reached main by fast-forward from `<branch>`, on the
      reviewer's word.
- [ ] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*).

The records item asks for an outcome. A CBC Run may write a script
that checks it and run it at every close. How a difference with an Output Shape is settled is the shapes-lifecycle Agent Rule's
(`.claude/rules/shapes-lifecycle.md` §3, *A difference at the close*).

For the Copy Change item, compare the Kit Copies `.claude/kit-version.md`
lists against main, where the Plan Step began. Check that each Copy
Change has a Change Record that says it, and show each with its
Change Record. The human decides each, the agent proposing. Copy
Changes that share one reason are linked: the reason is written in
full in one Change Record, and each other one says how its own Kit
Copy was affected and points at that one. If the one holding the
reason is reversed, the reason moves to one that stays.

**When every item is ticked and committed,** the next commit
replaces the Plan Step Gate with one line: the date, what the Plan
Step delivered, what diverged from the plan, and the commit that
holds the ticked Plan Step Gate. Example:
"Closed 2026-11-02: SLICE-1 closed, a retried order makes one
order; the key's expiry moved to SLICE-2; ticked Plan Step Gate at
`a1b2c3d`."

**A Plan Step can stop when another must come first.** It stays in
the plan, marked `[!]`: "stopped: <the Plan Step that comes first>",
naming the devlog entry that says why. Its Now line
keeps the stage it stopped at. Main takes its branch so far by
fast-forward, on the reviewer's word, and the next Plan Step is cut
from main. To resume, its branch is fast-forwarded to main, and it
restarts at that stage. Any stage whose input the other Plan Step
changed runs again. A ticked item stays ticked unless the other
Plan Step made it untrue.

**A trial names the close that judges it.** A change to how work is
done, put on trial, names the Plan Step whose close judges it. Its
verdict there is one line: kept, changed or dropped.

**An item given here that does not fit a Plan Step** is struck there, with its
reason. That is a finding about the item, not a Plan Step skipping
work.

## Step 0: Bootstrap                                [~]

Goal: the repo, the records and the agent's arrangement exist before
any content.
Now:
Gate:
Notes:

## Step 1: CBC Framing  (cbc-framing)               [ ]

<!-- This Plan Step opens on the CBC Run Briefing. It is the
     Plan Step's starting input, the first prompt of project work,
     committed unchanged at docs/system/framing/briefing.md
     (.claude/skills/cbc-framing/SKILL.md, The record — the CBC Framing…). The README purpose paragraph and the devlog's
     CBC Run Briefing line land here. Names given before it are
     working names. -->

Goal: know what we're building and why, before code.
Now:
Gate:
Notes:

## Step 2: Identity (name, description, remote)     [ ]

Goal: the project's public identity decided, not defaulted.
Now:
Gate:
Known already:
- the plan is read end to end against the CBC Framing Exports: each later Plan Step
  still stands as named, or is reworded in place, never kept
  silently.

Notes:

## Step 3: Infrastructure Establishment  (infra-establish)    [ ]

Goal: the services the Invariant Slices need stood up and constrained, each verified by a Catalog Check and a Behavioral Check.
Now:
Gate:
Notes:

## Step 4: CBC Bootstrap  (cbc-bootstrap)    [ ]

Goal: an empty but buildable, testable, runnable system wired to the
Runtime Ground, with the Adversity Harness proven on one adversity,
and System Readiness signed off by the reviewer.
Now:
Gate:
Notes:

## Steps 5..N-3: Invariant Slices  (cbc-slice, one Plan Step per Invariant Slice)    [ ]

Goal: two things are true at each close:
- the Invariant Slice is closed by an Evidence Test that creates
  its adversity;
- the order of the Invariant Slices left is decided again, never
  assumed from the first expectation.
Now:
Gate:
Notes:

## Step N-2: Retrospective  (retrospective)    [ ]

Goal: two things are true:
- every lesson the next CBC Run should act on is a decision in
  RETRO.md, with an example from this CBC Run and the place it
  lands;
- what only the next CBC Run can check is listed, each with the
  Plan Step that judges it.
Now:
Gate:
Notes: opens when the Invariant Slice Plan Steps close, before
Release, so it runs even if Release is skipped. What the reviewer
decides is the retrospective Agent Skill's.

## Step N-1: Apply the retrospective  (apply-retrospective)    [ ]

Goal: two things are true:
- this CBC Run hands over what its retrospective showed could be
  better, where that changes how its records read and not what it
  proved;
- RETRO.md says what happened to each decision.
Now:
Gate:
Notes: opens when RETRO.md closes. What the reviewer decides is the
apply-retrospective Agent Skill's.

## Step N: Release                                  [ ]

Goal: the system is handed to its audience, its Falsifiable Promise
shipped, observable, and reversible wherever it deploys.
Now:
Gate:
Known already:
- a CHANGELOG entry for the release;
- README true for a stranger, its commands verified on a clean
  machine;
- known issues filed in TODO.md;
- Release's own lessons added to RETRO.md, as decision blocks
  (`.claude/skills/retrospective/SKILL.md`, Stage 2, item 4).

Checked here, each unless this CBC Run records its own exclusion:
- monitoring and alerts in place;
- deploy and rollback documented and tried once.

Notes: opens when Step N-1 closes.
