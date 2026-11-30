# The agent's suggestion: a prepaid balance

<!-- A kept file: the agent's suggestion of a project idea, written
     here for the reviewer to draw on while the first Exploration Repo
     is explored. It is the agent's, from this repo's context: the
     earlier CBC Runs and what the Backend Kit needs. Nothing of it
     goes into the Exploration Repo's brief except on the reviewer's
     word (.claude/understanding/explore-project-idea.md §4, and §7,
     its second point). The open Plan Step names it, and it is deleted
     at that Plan Step's close. -->

## Why this one

A project idea small enough to check the Backend Kit, not to work
long on the project, yet wide enough that every Agent Skill of the
Backend Kit runs. Two others were weighed:

- **CBC Run 3's again, "never oversold":** familiar, but 376 commits
  under the old kit, and its answers are already in the reviewer's
  head, so the Backend Kit would not meet a fresh problem.
- **Idempotency alone:** one invariant, one slice. Concurrency goes
  untouched, and the Invariant Slice Registry holds a single entry.

## The project idea

An account holds money. Clients top it up, spend from it, and read
its balance and its history.

## What can go wrong

- Clients retry, so one spend can arrive twice.
- Two spends race for the last money at once.
- A client times out, and does not know whether its spend went
  through.

## Likely invariants

About three slices:

1. The balance never goes below zero, even under racing spends.
2. Each request takes effect once, however often it arrives.
3. The balance always equals the sum of its history.

## Why it fits a check of the Backend Kit

- Every Agent Skill runs: framing, the bootstrap, the stack's
  establish and serve, and slices with attack tests.
- No outside party: CBC Run 6's checkout needed a stand-in payment
  provider, which is project work, not a check of the kit.
- New: no CBC Run did it.
- Small: one account, one history, three operations.
