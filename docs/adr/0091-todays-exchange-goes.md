# 0091. Today's exchange goes, and Change is the one way

Date: 2026-11-29
Status: Accepted (2026-11-29, the reviewer, at the opening of the exchange manual's Plan Step; unchanged since). Supersedes 0036 in whole, and 0089 in part: its decision 1.

## Context

Two written ways stood for one job: sending the kit's files to a project repo, and reading back what it learned.

- **Today's exchange,** `docs/conventions/exchange/`, in git at `cd521300` (ADR-0036), written for CBC Runs. Its Agent Skills and Agent Rules run it: exchange-read, exchange-deliver, exchange-reading and working-a-reading here, and delivered-copies in each CBC Run.
- **Change,** simulated for Backend Repos: the Backbone Idea and its two Problem Domain Ideas (ADR-0087, ADR-0088), with read-copy-changes, judge-copy-changes and deliver-the-kit-update here, and change-a-kit-copy and take-the-kit-update in the Backend Kit.

The two disagree. A CBC Run records where it was last read; Change keeps that in the Maintainer Repo's Repo Register. A Delivery Note carries every verdict down; Change sends none. A CBC Run's edit is recorded in its Decisions Log and backlog; Change puts the Change Record beside the Kit Copy.

ADR-0089 kept today's exchange for CBC Runs 4, 5 and 6, read on 2026-11-26. None of CBC Runs 3 to 6 is working: the last commit in each is of 2026-10-29 or earlier, each tree clean. The rewrite's map sends the exchange manual's §3 to §6 to the Change texts (`temp/rewrite-map.md` §9, *Every text*).

## Options considered

- **Today's exchange stays beside Change,** for CBC Runs alone, until none is live, and only the manual's idea parts move. Rejected: two ways for one job stand side by side, a second home against one home, and the manual cannot go. No CBC Run is working that would need it.

## Decision

1. **Today's exchange goes.** Its manual and its five Agent Skills and Agent Rules are removed once every part is held by a text of the layers, or judged not needed.
2. **Change is the one way** a change travels between the Maintainer Repo and a project repo. It is the main text: a part of today's exchange it does not say is checked against it, never added as a rule from today's way.
3. **No CBC Run is read or delivered by today's way again.** A CBC Run whose work resumes becomes a Backend Repo first.

## Consequences

- The delivery waiting for the CBC Runs is not sent. Their kept lessons land with the texts they change (ADR-0089, decision 3).
- TODO's items about today's exchange end: each answered by Change, reworded, or moved into it as an open point.
- The Backend Kit's 8 Instruction Texts in `delivery/container/` stay there until the Backend Kit's files first leave the Maintainer Repo, with the delivered-copies Agent Rule, the Record Stubs, the Entry File and the scratch space README; the Pure Seed stays until the first Backend Repo's birth.
- The glossary keeps the Names of today's exchange, pointing at the manual in git, until the texts that use them are rewritten.
- ADR-0036's and ADR-0089's statuses name this ADR.
