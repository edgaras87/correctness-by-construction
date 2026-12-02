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

## Step: Bring the Backend Kit's waiting files to Change's way  (the commit-messages Agent Skill)    [~]

Goal: the Backend Kit holds Change's way and no other. The
delivered-copies Agent Rule and the Foundation Line are gone, and
every file that rested on them follows. A birth installs Change's two
Adapted Cases, the Backend Kit's Defined Terms and
`.claude/kit-version.md`.
Now: stage 9, the close.
Gate:

**At the opening.**

- [x] The Plan Step's branch `waiting-files-2026-12-02`, if it has one,
      is cut from main, and nothing of the Plan Step was done on main
      (2026-12-02, cut at `5c5af1f7`, before the opening commit).
- [x] This Plan Step Gate was written before the work started
      (2026-12-02, in the Plan Step's opening commit).
- [x] The Plan Step's Work Approach is known: the stages its Notes
      list, from the moves of the rewrite's earlier Plan Steps.

**The Plan Step's own items.**

- [x] `delivery/container/.claude/rules/delivered-copies.md` is gone.
      No Living Text names it, or the delivered-copies Agent Rule, but
      history and this Plan Step, by `git grep`. The approach-drafting
      Approach on Trial points at change-a-kit-copy (decision 6). (2026-12-02, `fe47bab5` and `5891ed9b`; by `git grep`, only history, this Plan Step, TODO's dated Ideas, and `temp/` drafts, left as with the exchange manual)
- [x] No file in the repo carries a `foundation:` line, by `git grep`.
      The lines of decision 9's table follow, each as decided there. (2026-12-02, `2044f667` and `868530e1`)
- [x] No Agent Skill Template points at delivered-copies; each still
      says copy and fill. The spring-boot and postgres-setup
      walkthroughs hold the off-template steps where they are used.
      infra-establish's understanding text §3 says why (decision 2). (2026-12-02, `babfd477`)
- [-] ~~Every file under `knowledge/adapted-cases/` carries the Backend
      Kit's header, but the 15 a Backend Repo owns from birth: the 9
      Record Stubs, Entry File and scratch space README, and the 6
      hygiene files, by script. TODO's rewrite item holds the Idea on
      the header and change-a-kit-copy's `paths:` at each later move
      (decision 3).~~ (struck at stage 2, with decision 3; moved to
      TODO's "Tell a Kit Copy by a list of the Backend Kit's files, not by headers")
- [x] TODO's "Tell a Kit Copy by a list of the Backend Kit's files, not by headers" names every file a birth ships without the Backend Kit's
      header, with its count by script (decision 3). (2026-12-02, `6cae60f1`)
- [x] change-a-kit-copy's `paths:` include `.claude/defined-terms.md`,
      and its understanding text holds no open point on where the
      Defined Terms sit. The Entry File's Record Stub names the path
      once. Every Defined Term the Kit Copies use has an entry in the
      terms text, by script (decision 4). (2026-12-02, `c2dfe2ac` and `e3fcae70`; by script, every Defined Term in Change's two Adapted Cases and in the lines this Plan Step added has an entry)
- [x] deliver-the-kit-update's open point on where each kind of file
      lands has its trigger TODO's "Tell a Kit Copy by a list of the Backend Kit's files, not by headers", and its input the Pure Seed's copy
      lines (decision 5). (2026-12-02, `a155d9a9`)
- [x] The Decisions Log's Record Stub holds no birth entry, and no
      Delivery Pin or Read-Through Commit. The backlog's Record Stub
      has no *To the deliverer*. The scratch space README says a Kit
      Update arrives in `temp/`, taken by the take-the-kit-update Agent
      Skill. The Entry File's Record Stub points at change-a-kit-copy,
      and points nowhere in the Maintainer Repo (decision 7). (2026-12-02, `e3fcae70`)
- [x] The establishment walk's Stage 4 no longer offers a reference
      under *To the deliverer* (decision 7; found at the opening). (2026-12-02, `e3fcae70`)
- [x] The playbook's retrospective Plan Step names no CBC Run Ask
      (decision 12). (2026-12-02, `e3fcae70`)
- [x] The container's glossary has none of its 6 entries named in
      decision 8, and its 4 changed entries read as decided there. The
      three glossaries' headers point at change-a-kit-copy (decision 8). (2026-12-02, `fe47bab5`)
- [x] take-the-kit-update's item 4 gives the form of
      `.claude/kit-version.md`: `Kit Version: <commit>` and
      `Version Snapshot: <commit>` (decision 10). (2026-12-02, `c2dfe2ac`; the label written `Version snapshot`, as Change writes it)
- [x] `delivery/installs/pure-seed.md` copies Change's two Adapted
      Cases and the terms text, and writes `.claude/kit-version.md`
      with the full commit hash, all in the second seed commit. It
      fills no Decisions Log placeholder. Its copy lines, run into a
      scratch folder, land each file identical to its source. Its step
      6 check and step 7 prompt name what it now copies (decision 10). (2026-12-02, `76ada18c`; run whole into a scratch folder: four seed commits, each new file identical to its source)
- [x] `delivery/README.md` and `ARCHITECTURE.md` say nothing this Plan
      Step makes untrue; the plural "convention Agent Rules" is gone. (2026-12-02, `15575ab1` and `31418780`)
- [x] TODO's birth item's Idea on the step 6 check names Change's two
      Adapted Cases and the terms text. The map's rows for
      delivered-copies and the Pure Seed say what happened. (2026-12-02, `15575ab1`)
- [x] The layers of knowledge, in keeping knowledge, and the two Change
      texts say nothing this Plan Step makes untrue. (2026-12-02, read; nothing untrue, nothing changed)
- [x] `CHANGELOG.md` is unchanged: no entry (decision 11). (2026-12-02, by `git diff`)

**Known already.** The commit-messages Agent Skill has no *Gates*
section.

**At the close.**

- [x] Every link and path in the records resolves. (2026-12-02, by script: every miss is a path in a Backend Repo or a dated line)
- [x] Every ADR a record cites exists. (2026-12-02, by script: 36 cited, none missing)
- [x] Each pair of copies agrees, such as the worked example in the
      cbc-framing Agent Skill and in the cbc-slice Agent Skill. (2026-12-02, by `cmp` and `diff`: the worked examples, and the approach-drafting Approach on Trial with the container's)
- [x] No line of Living Text in a record the Plan Step touched, or one that
      mentions its subject, still says "now", "today" or "not yet"
      about something the Plan Step changed. (2026-12-02, by `grep` of the lines added; TODO's new item's "once the delivered-copies Agent Rule goes" fixed at the close)
- [x] New and changed text meets `.claude/rules/writing.md`. (2026-12-02)
- [x] Every commit on `waiting-files-2026-12-02` follows the commit-messages Agent Skill.
      Its subjects are counted by script: one up to 70 characters
      passes, and one past 70 is the reviewer's to keep or rewrite
      (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*). (2026-12-02, by script: 14 subjects from `5c5af1f7` exclusive to `31418780`, longest 70, none past 70)
- [x] No commit straddles agent and project paths
      (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*). (2026-12-02, by script over the same 14)
- [x] Each fact under the Notes' "Noticed for other ideas" is placed,
      or goes to TODO
      (`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md` §3, *The plan*). (2026-12-02: each is placed, as the Notes say)
- [x] The Plan Step's lessons are written back where they came from:
      conventions, the playbook, the concept. (2026-12-02, on the
      reviewer's word: two Ideas on TODO's rewrite item, the Pure Seed
      run whole when a shipped folder empties, and a going text's
      defined names grepped at the opening)
- [x] `CLAUDE.md` read top to bottom; each line still passes its
      three tests, or leaves (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*). (2026-12-02: unchanged, each line passes)
- [x] Each Approach on Trial the Plan Step drafted or used has this
      use's dated note, and was handed over for evaluation
      (`.claude/approaches-on-trial/approach-drafting.md` §3, *Close*). (2026-12-02: none drafted or used)

Notes: opened 2026-12-02, the twenty-seventh Plan Step of TODO's
"Rewrite today's Maintainer Repo into the layers model, by the map".
It is TODO's "Bring the Backend Kit's waiting files to Change's way",
whole, which left TODO at this opening; its words are in git at
`5c5af1f7:TODO.md`. The Pure Seed changes only for what a birth must
leave; how a birth runs stays TODO's birth item's.
Decisions, each on the reviewer's word, before the opening:
1. the cut: the whole item in one Plan Step, so each line changes
   once. The Record Stubs follow from the Agent Rule's going;
2. rule 8, Agent Skill Templates, in three parts: copy and fill, in
   each template's header, its why already in infra-establish's
   understanding text §3, *Why files to copy*; only the pointer to
   rule 8 leaves the header; a template changed only as a Copy Change,
   as change-a-kit-copy says of every Kit Copy; the off-template
   steps written in place in the spring-boot and postgres-setup
   walkthroughs, their why one sentence in that §3. Nothing new in
   change-a-kit-copy or Change;
3. ~~the 13 references and 9 Agent Skill Templates take the Backend
   Kit's header. The 9 Record Stubs, Entry File and scratch space
   README, and the 6 hygiene files, stay without: layer 2 makes them
   the Backend Repo's own from birth (records, in CBC backend design
   §2; agent files, in CBC backend design §2; repo hygiene, in CBC
   backend design). The files still shipped from `delivery/` take the
   header at their own move, an Idea on TODO's rewrite item.~~
   Turned at stage 2, 2026-12-02, on the reviewer's word: a header is
   a message to the agent in a file people read. A list of the
   Backend Kit's files, ours and a copy in the Backend Repo, can tell
   a Kit Copy instead. That is a design change: change-a-kit-copy,
   Change §3.6 and the 37 headers already written change with it. So
   it is TODO's own item, done after this Plan Step and before the
   birth: TODO's "Tell a Kit Copy by a list of the Backend Kit's
   files, not by headers". No header is added here, so no line
   changes twice;
4. the Backend Kit's Defined Terms land at `.claude/defined-terms.md`:
   under `.claude/` with every Kit Copy, not under `rules/`, since the
   terms text is searched, never loaded (Defined Terms, in CBC backend
   design §4). The Entry File names the path once, and the 24 lines
   that say "the Backend Kit's Defined Terms" stay. Weighed:
   `docs/defined-terms.md`, a Kit Copy among the repo's own documents;
   a path in each of the 24 lines;
5. the birth sets where each file lands, by the Pure Seed's copy
   lines. deliver-the-kit-update's open point stays, its trigger
   TODO's "Tell a Kit Copy by a list of the Backend Kit's files, not by headers" (decision 3), its input the Pure Seed's copy lines. Weighed: a table of landings in that Agent
   Skill now, a second home before any Kit Update needs it;
6. the delivered-copies Agent Rule goes whole, nothing new written.
   Each part measured against Change: rule 1's pin, by the Kit
   Version and the *settled snapshot*; its "never renamed or deleted",
   Change's known case of a Kit Copy no longer used; rule 2, by
   change-a-kit-copy, its "any project would want" changed by Change's
   proposal; rule 3, weighed and rejected in Change, in CBC backend
   design §2; rule 4, by the Look for Lessons; rules 5 and 6, by
   take-the-kit-update; rule 7, by change-a-kit-copy rule 1; rule 8,
   decision 2. The approach-drafting Approach on Trial points at
   change-a-kit-copy;
7. the Record Stubs, the Entry File and the scratch space README
   change only in their lines of today's way, each from layer 2: the
   Decisions Log's birth entry and its placeholder paragraph go, and
   its retrospective line reads as agent files, in CBC backend design
   §3; the backlog's *To the deliverer* goes; the scratch space README
   says a Kit Update arrives, and drops "never committed"; the Entry
   File points at change-a-kit-copy, drops the Delivery Pin from its
   Records Table, names `.claude/defined-terms.md`, and its pointer
   into the Maintainer Repo stands alone. The Pure Seed's two
   Decisions Log `sed`s go. Not now: "Concept Deliverer" in a line
   that does not rest on today's way, TODO's rename item's;
8. the three glossaries: 6 entries go, Delivery Pin, Read-Through
   Commit, Delivery Note, Delivery Staging, Delivery Take and CBC Run
   Ask; 4 change, Receipt Branch, Agent Rule's example to "one-home
   rule 2", Agent Skill Template's pointer to infra-establish's
   understanding text §3, Decisions Log to the agent's own setup
   decisions; the three headers point at change-a-kit-copy. Not now:
   Concept Deliverer, CBC Run, CBC Run Reading, Pure Seed and Idea
   Model, QUESTION-2's fold or TODO's rename item's;
9. the Foundation Line goes with its last file:
   | Where | What changes |
   |---|---|
   | writing rule 9, ours and the Backend Kit's `rule.md` | the line on a Foundation Line's value goes |
   | the Backend Kit's writing understanding text | its four things written otherwise become three |
   | `.claude/rules/foundation-check.md` | step 1 drops files with a Foundation Line; step 2 goes; steps 3 to 6 renumber, and the 2 step references follow |
   | `.claude/understanding/foundation-check.md` §4 | the marks are the folders alone; "its steps unchanged but for their pointers" names this change |
   | `one-home-in-keeping-knowledge.md` §4, *The Change Walk* | the search in Foundation Lines goes |
   | `ARCHITECTURE.md` §2.3 | its Foundation Line sentence goes, with the plural "convention Agent Rules" |
   | the Borrow Tables of these texts | the Foundation Line row goes where unused |

   Not now: `docs/glossary.md`'s entry, while the model-placing
   Approach on Trial uses the name (QUESTION-2). The `.claude/` lines
   go in an agent commit of their own, after the project commit;
10. the Pure Seed: Change's two Adapted Cases and the terms text
    copied in the second seed commit, beside one-home and writing;
    `.claude/kit-version.md` written there, one line, the full commit
    hash; the Decisions Log's `sed`s gone; step 6's check and step 7's
    prompt name what is new, and "no provenance header" becomes no
    header but the Backend Kit's own, on the Kit Copies. The form of
    `.claude/kit-version.md` is take-the-kit-update's item 4's, two
    lines, and the Pure Seed's line follows it. The seed commits'
    subjects keep the short hash;
11. no `CHANGELOG.md` entry: a change of the delivery is none
    (`CHANGELOG.md`, its header comment; ADR-0039).
Decisions, each on the reviewer's word, during the work:
12. at stage 3: the playbook's retrospective Plan Step loses its goal
    "this CBC Run's CBC Run Asks point to those decisions", at stage 4.
    CBC Run Asks went with the delivered-copies Agent Rule, and nothing
    in a Backend Repo sends lessons up: the Maintainer Repo reads them.
    What the retrospective hands over is the playbook's own rewrite's;
13. at stage 4: the approach-drafting Approach on Trial's hand-over
    "under TODO's *To the deliverer*" stays until its own move in the
    rewrite, which decides how a Backend Repo hands over its own
    Knowledge on Trial (Change, in keeping knowledge §5, question 5).
    An Idea on TODO's rewrite item keeps it from being missed;
14. at stage 8: `ARCHITECTURE.md`'s rule "An Agent Skill never spans
    two groups, and nothing that needs Spring, PostgreSQL, Maven or
    podman sits under `method/`" goes, and its count of rules becomes
    ten. No Agent Skill is left in a group: the stack's three sit
    beside the method's in layer 3, kept apart by the Pure Seed's own
    loop and infra-establish's understanding text. Weighed: the rule
    rewritten for layer 3, a rule written before any need.
Found at the opening:
- 32 lines in 20 files name delivered-copies, by `git grep -c
  delivered-copies -- delivery knowledge/adapted-cases`: 13 point at
  rule 8, in 8 templates and 3 references; 1 at rule 4, the
  establishment walk's Stage 4, which offers a new reference under
  *To the deliverer*; 5 in the 4 Record Stubs, Entry File and scratch
  space README; 9 in the container's glossary; 1 in each of the other
  two glossaries; 1 in the approach-drafting Approach on Trial; 1 in
  the Backend Kit's writing `rule.md`;
- 37 of the 74 files under `knowledge/adapted-cases/` carry no Backend
  Kit header, by script: 13 references, 9 templates, 9 Record Stubs,
  Entry File and scratch space README, 6 hygiene files;
- 24 files under `knowledge/adapted-cases/` say "the Backend Kit's
  Defined Terms", by `git grep -l`; the Pure Seed copies no terms text;
- 1 file carries a `foundation:` line, delivered-copies, by `git grep -l`;
- the map's QUESTION-7 puts birth's idea in Change, which keeps birth
  as the start (§3.7 there); its steps are the birth item's;
- none of the map's §8 rows lands with these files: the row on the
  CBC Runs' Approaches on Trial and check scripts lands with the
  Backend Kit's parts for birth;
- 2 lines name the item: `ARCHITECTURE.md`'s invariant row on the
  groups, and deliver-the-kit-update's open point. The row points at
  this Plan Step from the opening; whether its invariant stands, with
  no Agent Skill left in a group, is weighed at stage 8. The open
  point changes at stage 7, an agent commit.
Stages:
1. the opening;
2. rule 8: the templates, the walkthroughs, infra-establish's
   understanding text (decision 2); the TODO item of decision 3;
3. the delivered-copies Agent Rule goes, its pointers followed, the
   glossaries changed (decisions 6 and 8);
4. the Record Stubs, the Entry File, the scratch space README, and the
   establishment walk's Stage 4 (decision 7);
5. Change's two Adapted Cases: change-a-kit-copy's `paths:` and open
   point, take-the-kit-update's item 4 (decisions 4 and 10);
6. the Pure Seed (decision 10);
7. the Foundation Line, a project commit then an agent commit; then
   deliver-the-kit-update's open point, an agent commit (decisions 5
   and 9);
8. the followers: `delivery/README.md`, `ARCHITECTURE.md`, TODO, the
   map, the layers text and the Change texts;
9. the close.
Noticed for other ideas:
- the container holds no `.claude/skills` or `.claude/rules` since
  delivered-copies went, so the Pure Seed's step 2 finds neither:
  placed in TODO's birth item, its Idea on step 2 (`15575ab1`);
- the approach-drafting Approach on Trial's hand-over under *To the
  deliverer*: placed in TODO's rewrite item (decision 13, `f893eb5c`);
- the playbook's retrospective goal on CBC Run Asks: placed, decision
  12 (`e3fcae70`).
