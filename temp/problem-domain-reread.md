# The Problem Domain Ideas, reread

<!-- A draft: the findings of the open Plan Step "Reread the Problem
     Domain Ideas" (PLAN.md), listed under each Backbone Idea before
     its fixes. Each finding names its file, section, quote, the
     question it answers, the agent's recommendation and, once the
     reviewer decides, its ending. The four questions are the Plan
     Step's Notes'. Deleted at the Plan Step's close; git keeps every
     version. -->

## 1. Commit sets

Read whole: `knowledge/backbone-ideas/commit-sets.md`, beside
`knowledge/problem-domain-ideas/keeping-knowledge/commit-sets-in-keeping-knowledge.md`
and
`knowledge/problem-domain-ideas/cbc-backend-design/commit-sets-in-cbc-backend-design.md`.

Question 1 finds nothing: neither Problem Domain Idea reads as an
account, and each lived case sits only in its header's first sources.

**F1.** Keeping knowledge, §3, *A follower for the agent files*.
- Quote: "A Commit Plan plans an agent file's follower as a commit
  of its own, after the text it follows."
- Question 2: the split of agent files holds in every repo
  (`knowledge/backbone-ideas/commit-messages.md` §4, *What shares a commit*),
  and the Backbone Idea already says it, split when met
  (`knowledge/backbone-ideas/commit-sets.md` §4, *How the commits are split*).
  What differs here is how often: the agent files are built on ideas
  this same repo keeps, so a follower is common, and worth planning.
  The text does not say so, and reads as a rule for every repo.
- Recommendation: it stands, with one sentence: elsewhere a follower
  is rare and split when met; here it is common, so it is planned.
- Ending: stands, with that sentence before its rule, on the
  reviewer's word. Raising the rule to the Backbone Idea was
  rejected: in a Backend Repo a follower is rare.

**F2.** Keeping knowledge, §4, *The sweep weighs most*.
- Quote: "Older text is often wrapped, so a search line by line
  misses a name broken across two lines. So the sweep before the
  close finds most here."
- Question 2: the wrapped line is the Backbone Idea's already
  (`knowledge/backbone-ideas/commit-sets.md` §6, *The close*).
- Question 4: "weighs most" and "finds most" rank the sweep above the
  close's other checks; the source is one missed quote.
- What differs here: many Fact References point at each text, so a
  moved home reaches many files; older text is wrapped and newer text
  is not, since writing rule 11 set no line width.
- Recommendation: keep those two, drop "most", and retitle the
  section, such as *The sweep's reach*. No text quotes the title;
  the layers document's row for the idea, §3.2.1, sums it up and
  changes with it.
- Ending: fixed as recommended, on the reviewer's word: retitled
  *The sweep's reach*; the two that differ kept, the fact of wrapped
  text stated with no pointer to the writing rules, its source in the
  header.

**F3.** CBC backend design, §2, *Coherent as software*.
- Quote: "A module and the architecture paragraph that maps it land
  in one commit."
- Question 4: its source, the Backend Kit's commit-plan Agent Skill
  §3, gives it as an example of the revert test, not a rule; as the
  section's one rule, it is narrower than the section's point.
- Recommendation: the module and its paragraph stay as the example
  in the prose; the rule says the point: a commit reverted alone
  leaves the software, and the text that describes it, coherent.
- Ending: fixed as recommended, on the reviewer's word.

Checked and standing: "Nothing else differs", the CBC backend design
idea's opening, is set by the commit-plan manual's Plan Step's
decision C, on the reviewer's word.

## 2. The layers of knowledge

Read whole: `knowledge/backbone-ideas/layers-of-knowledge.md`, beside
`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`,
its one Problem Domain Idea. What it adds, where each layer is kept,
is this Problem Domain's own; most findings sit in its §5, *Open
questions*.

**G1.** §5, question 7, *A table of this repo's own Adapted Cases*.
- Quote: "With one, Defined Terms, a table adds little. Its trigger:
  the second of this repo's own Adapted Cases."
- Question 4: `.claude/understanding/` holds 14 texts, by `ls`; the
  sentence is false and the trigger has passed.
- Recommendation: the false sentence goes, and the question says it
  is due; its answer is a TODO item, due at the rewrite's close,
  since the rewrite adds more of this repo's own Adapted Cases.
- Ending: fixed as recommended, on the reviewer's word; its TODO
  item, "Decide whether the layers document lists this repo's own
  Adapted Cases in a table", due at the rewrite's close.

**G2.** §5, question 4, *Which other ideas are Backbone Ideas*, and
§3.1's line on it.
- Quote: "of today's project-agnostic ideas, beyond how an agent
  works and CBC design (§3.1)."
- Question 4: 11 Backbone Ideas stand now. The map answers the
  question (`temp/rewrite-map.md` §10, *Shared questions*,
  QUESTION-7), and says this document's §5 takes the answer when the
  rewrite reaches it.
- Recommendation: it stands, left to the map.
- Ending: stands, on the reviewer's word: the map plans the change,
  and making it now would do the map's work twice.

**G3.** §5, question 2, *What then points at it*.
- Quote: "the simulation's opening and the problem file's §2.1. Then
  `temp/`'s old files, one by one, and how today's ways are written
  across the drafts."
- Question 3: a list of work, not a question of this idea. Both
  files named point here now, 2 and 17 lines by `grep`; the rest is
  TODO's rewrite item.
- Recommendation: it goes; questions 3 to 7 become 2 to 6, and each
  pointer to them follows: this document's §3, `docs/models/tiers.md`
  and `temp/rewrite-map.md`.
- Ending: fixed as recommended, on the reviewer's word. Four
  pointers follow: this document's §3, the problem file's table,
  `temp/common-ground/common-ground-problem.md`, and two in
  `temp/rewrite-map.md`, one with no path; `docs/models/tiers.md`
  names question 1, which keeps its number.

**G4.** §5, question 5, *What one Adapted Case holds*.
- Quote: "as the facts-in-sync manual stood under two Agent Rules,
  until its rewrite gave each an understanding text of its own."
- Question 1: history as the example.
- Recommendation: today's cases instead: most Adapted Understanding
  Texts hold one Instruction Text; a few hold several, such as repo
  hygiene's three files at the root and the Entry File's set.
- Ending: fixed as recommended, on the reviewer's word; the question
  stays open.

**G5.** §5, question 1, *A kit for new Maintainer Repos*.
- Quote: "`cbc-concept`, once close to a second Maintainer Repo,
  ended as a rebuild and is kept only as a source (ADR-0082)."
- Question 1: an account; it is only the reason "There is one
  Maintainer Repo so far" holds.
- Recommendation: it moves to the header's first sources.
- Ending: fixed as recommended, on the reviewer's word; the question
  stays open.

**G6.** §3.3, *The Adapted Case layer*.
- Quote: "A Backend Repo's Knowledge on Trial is kept in the Backend
  Repo, comes from no Kit Copy, and is handed over at its close."
- Question 3: the hand-over is how knowledge travels, Change's
  subject; Change, in keeping knowledge, §5, question 5, points here
  for it.
- Recommendation: the hand-over moves to Change, in keeping
  knowledge, at stage 5; this line keeps where such a text is kept.
- Ending: moved, on the reviewer's word, at stage 5, in one commit
  with Change, in keeping knowledge, so neither text points at
  nothing; until then the line stands. Done at stage 5, J1.

**G7.** §3.3.1, *Keeping knowledge*.
- Quote: "and are part of the Backend Kit (§3.3.2)."
- Question 3: §3.3.2 points back at §3 for the same fact; the home
  is §3.
- Recommendation: it points at §3.
- Ending: fixed as recommended, on the reviewer's word.

Checked and standing: §3.5's folder rules, set by ADR-0084; question
1's trigger, set by ADR-0038.

## 3. How an agent works

Read whole: `knowledge/backbone-ideas/how-an-agent-works.md`, beside
`knowledge/problem-domain-ideas/keeping-knowledge/how-an-agent-works-in-keeping-knowledge.md`
and
`knowledge/problem-domain-ideas/cbc-backend-design/how-an-agent-works-in-cbc-backend-design.md`.

**H0.** Both ideas' §3, *What the work showed*, weighed again, as the
gate asks.
- Question 1: dated evidence, counts and incidents, at first sight
  an account.
- Weighed: the Backbone Idea's §10, *Claims*, makes a claim
  `evidenced` only when seen in a Problem Domain's work, and has each
  Problem Domain Idea list that evidence under the claim's label.
  The evidence is the support for each status, not a story told in
  place of understanding; without it, the claims marked `evidenced`
  stand on nothing.
- Recommendation: it stands, as placed.
- Ending: reopened at the reviewer's question, whether the proof
  should live in records: it moves, on the reviewer's word. A case is
  the reason for a claim's status line, so it is named in the
  header's first sources, pointing at its record, as decision C of
  the commit-plan manual's Plan Step says. Each body's §3 names only
  the claims its work showed. The Backbone Idea's §10 changes to
  match: it said each Problem Domain Idea lists the evidence, a rule
  from the Agent Model older than decision C. Its outside studies
  stay: citations, not a Problem Domain's work. H2's bullet goes with
  the move.
  Then, at the reviewer's second question, what this layer should
  hold for the idea: how rules reach the agent in its kind of repo,
  and what differs there. A list of the claims each work showed is a
  ledger, a record, and does not say that. So §3 goes from both
  bodies whole, and the cases leave their headers too. Whether a
  claim is `evidenced` is the Backbone Idea's §10, so its header
  names each case, with its record: the devlog where it holds one,
  the Agent Model in git for the rest. Each idea's open questions
  become its §3; each Borrow Table drops the terms §3 alone used.
  Our commit-messages understanding text pointed at keeping
  knowledge's §3 for A1's count; it points at claim A1 instead, with
  no count retold, in an agent follower (`94d2b4b9`). The two commit
  messages ideas' §3 also pointed at the removed sections, missed by
  the first grep; at the reviewer's word each was rewritten to its
  rule alone, its retold case gone. The two now say the same, a
  question for stage 9.

**H1.** Keeping knowledge, §2, *The same channels*.
- Quote: "The rules are written for the Backend Repos, where nobody
  watches the agent work. An agent in the Maintainer Repo, the repo
  that writes them, meets the same channels all the same."
- Question 2: it says nothing that differs here, and its first
  sentence is half true: this repo also writes its own Adapted Cases
  and works by them, as the header says.
- What differs here: who sees a miss. The reviewer reads each commit
  at its boundary, so a rule that did not reach the agent shows in
  the session; in a Backend Repo it shows only at read-back.
- Recommendation: §2 says both: this repo writes two sets of rules,
  and its misses are seen in the session.
- Ending: fixed as recommended, on the reviewer's word; the title
  stays.

**H2.** Keeping knowledge, §3, A1's third bullet.
- Quote: "The question it raised, whether the limit was only
  unenforced or set wrong, is answered by two numbers … Here the
  commit-plan Agent Skill's own revision form, `docs(agent): revise
  commit plan — `, takes 34 before saying what changed."
- Question 1: how a question was answered, an account.
- Question 3: the answer, 50 and 70, is commit messages'
  (`knowledge/backbone-ideas/commit-messages.md` §3, *The subject*).
- Question 4: false now: both commit-plan Agent Skills give the form
  as `docs: revise commit plan — `, since the commit-plan manual's
  Plan Step, decision A.
- Recommendation: the bullet goes; A1's first two bullets are its
  evidence, and stay.
- Ending: goes, with H0's move.

**H3.** CBC backend design, §3, P2.
- Quote: "The test that can run: the Maintainer Repo reads a Backend
  Repo that holds one rule both ways, pointed at from an Agent Skill
  at its moment, and from the Entry File alone."
- Question 3: under *What the work showed*, it shows nothing; it is a
  test that could be run.
- Recommendation: it moves to §4, *Open questions*, as a test a
  Backend Repo can give for P2.
- Ending: fixed as recommended, on the reviewer's word.

**H4.** CBC backend design, §2, *The case nobody watches*, found at
the reviewer's question.
- Quote: "The rules are written for it, and it is the case nobody
  watches".
- Question 4: a human works with a Backend Repo's agent; CBC Run 3
  stopped at each of 44 commits for a human's word (commit messages,
  in CBC backend design, §4). What is true is narrower: the
  Maintainer Repo, which writes the rules, cannot see the agent work,
  and sees what it left only at read-back. The Agent Model's words
  were "the case nobody can watch", said by the writer of the rules.
- Recommendation: §2 says the narrower fact, retitled; every pointer
  to the old title follows.
- Ending: fixed, on the reviewer's word: retitled *Seen only at
  read-back*. Four texts follow: the glossary's Told Channel entry,
  the Tiers Model's §3.2, the layers document's row, and commit
  messages, in CBC backend design, §4's first sentence, rewritten
  once here. That section's own title, *The stop, with nobody
  watching*, is stage 9's.

Checked and standing: the CBC backend design idea's "matters most
here" carries its reason, the read-back; its §2's warning told by
hand has its source, the Tiers Model's §3.2.

## 4. Defined Terms

Read whole: `knowledge/backbone-ideas/defined-terms.md`, beside
`knowledge/problem-domain-ideas/keeping-knowledge/defined-terms-in-keeping-knowledge.md`
and
`knowledge/problem-domain-ideas/cbc-backend-design/defined-terms-in-cbc-backend-design.md`.

Question 1 finds nothing, and each limit has its source.

**I1.** CBC backend design, §3, *The mark*.
- Quote: "A Backend Repo's agent and its human read a Kit Copy in Markdown,
  as plain English, unless something shows a word is not." And the
  rule: "written the same at every use."
- Question 2: both are the Backbone Idea's
  (`knowledge/backbone-ideas/defined-terms.md` §2, *Why it is marked*),
  retold with no pointer.
- What differs here: a Defined Term is bold only in the Backend Kit's
  terms text, the one file a Backend Repo has for definitions.
- Recommendation: §3 keeps what differs, and points at the Backbone
  Idea's §2 for the rest.
- Ending: fixed as recommended, on the reviewer's word.

**I2.** Keeping knowledge, §3, *Where it is defined*.
- Quote: "A Defined Term is defined at the highest layer it holds".
- Question 2: every Problem Domain has the four layers, so the rule
  holds in each. The Backbone Idea's §4, *Where it is defined*, says
  only half of it: one every Problem Domain shares is defined there.
- Recommendation: the rule goes up to the Backbone Idea's §4;
  keeping knowledge's §3 keeps it as one line pointing up, so the
  defined-terms Agent Rule's rule 5, which names keeping knowledge's
  §3 as its source, still points at a line that says it.
- Ending: fixed as recommended, on the reviewer's word; §3's
  paragraph before its rules, the same fact in prose, goes up too.

Checked and standing: the mark, two or more capitalized words and
bold once, sits in each, since it rests on writing in Markdown, which
not every Problem Domain must; each open question has its trigger;
"an agent opens a whole file unless told otherwise" is the reason for
searching by the bold mark, and holds for the tool.

## 5. Change

Read whole: `knowledge/backbone-ideas/change.md`, beside
`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md`
and
`knowledge/problem-domain-ideas/cbc-backend-design/change-in-cbc-backend-design.md`.

Question 1 finds nothing in the bodies: each "other ways were
weighed" is a reason, not an account.

**J1.** Keeping knowledge, §3.7, *The cases*, and §5, question 5:
G6's move, decided at stage 2.
- Quote: "It is Knowledge on Trial, handed over at the Backend Repo's
  close (the layers document's §3.3)."
- Recommendation: §3.7 states the hand-over as its home, with no
  pointer; question 5 points at §3.7; the layers document's §3.3
  keeps where such a text is kept, and points here for the
  hand-over.
- Ending: fixed as decided at stage 2, G6's ending.

**J2.** Three twins between the two Change ideas, no owner marked.
- Where:
  - where the Change Record sits, and what it holds: keeping
    knowledge §3.1, and CBC backend design §2;
  - when a Kit Update is taken: keeping knowledge §3.6, *Before the
    Update Take*, and CBC backend design §3, *When it is taken*;
  - what a Change Record stands against: keeping knowledge §3.6, and
    CBC backend design §3.
- Question 3: twins are allowed, since a fact two Problem Domains
  share is written into each one's own adaptation
  (`knowledge/backbone-ideas/layers-of-knowledge.md` §3.2, *The
  Problem Domain layer*). But no copy says it follows the other, so
  an edit to one shows nothing about the other
  (`.claude/rules/one-home.md`, rule 5).
- Recommendation: each follower gains a Fact Reference to its owner,
  and no word changes:
  - the Change Record's place and contents: owned by keeping
    knowledge §3.1, where the Change Record's definition points; CBC
    backend design §2 cites it;
  - when a Kit Update is taken, and what a Change Record stands
    against: owned by CBC backend design §3, the Backend Repo's side,
    as keeping knowledge §3.6 already says; keeping knowledge §3.6
    cites it.
- Ending: fixed as recommended, on the reviewer's word.

Checked and standing: the lines in §3.2 and §3.7 that say what holds
today state a known gap with the exchange manual, each with its
trigger; "the human works on one project at a time" is set by the
simulation, the texts' named source.

## 6. Repo hygiene

Read whole: `knowledge/backbone-ideas/repo-hygiene.md`, beside
`knowledge/problem-domain-ideas/keeping-knowledge/repo-hygiene-in-keeping-knowledge.md`
and
`knowledge/problem-domain-ideas/cbc-backend-design/repo-hygiene-in-cbc-backend-design.md`.

The Backbone Idea and keeping knowledge's idea find nothing.

**K1.** CBC backend design, §2, *At birth*.
- Quote: "One Backend Repo ignored that file itself, before the Hygiene
  Base did. The Hygiene Base has carried it since."
- Question 1: how the rule came about, an account. The understanding
  is the line before it: the person's own instructions to the agent
  are theirs, in their checkout, which differs from the Maintainer
  Repo, which tracks that file.
- Recommendation: the two sentences move to the header's first
  sources, as the reason for the rule; the line before them and the
  rule stay.
- Ending: fixed as recommended, on the reviewer's word.

**K2.** CBC backend design, §3, *The stack's lines*.
- Quote: "One Backend Repo appended its stack's lines at that Plan
  Step. The next three wrote them by hand: nothing gave them a Stack
  Overlay."
- Question 1: an account, the reason for the rule that the Backend
  Kit holds a Stack Overlay for each stack, and for the open
  question. The header already names the three readings that found
  it.
- Recommendation: the two sentences go; the header's line on the
  three readings becomes the reason, with a phrase for the one
  Backend Repo that appended them at that Plan Step.
- Ending: fixed as recommended, on the reviewer's word.

**K3.** A twin with no owner marked.
- Where: "a Stack Overlay is written for each stack a Backend Repo
  builds on", keeping knowledge §3, *The Backend Kit's files*; and
  "The Backend Kit holds a Stack Overlay for each stack a Backend Repo
  builds on", CBC backend design §3's rule.
- Question 3: the Maintainer Repo writes and keeps the Backend Kit's
  files, so keeping knowledge owns it (`.claude/rules/one-home.md`,
  rule 5).
- Recommendation: CBC backend design's rule cites keeping knowledge's
  §3, as stage 5's J2 did.
- Ending: fixed as recommended, on the reviewer's word.

## 7. Records

Read whole: `knowledge/backbone-ideas/records.md`, beside
`knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md`
and
`knowledge/problem-domain-ideas/cbc-backend-design/records-in-cbc-backend-design.md`.

Nothing found. Each section of both ideas is understanding, and holds
what differs in its Problem Domain: the Maintainer Repo's plan holds
one Plan Step, its ADRs have no page limit, and it keeps no
changelog; a Backend Repo is born with Record Stubs, keeps its
finished Plan Steps as the playbook's evidence, writes an ADR in
under a page, and logs releases. The retrospective's and CBC design's
parts point at their homes. CBC backend design's limits on the
playbook and the ADR were checked against the project-recording
manual, its last state in git at 3bb95746: §9.6, *A playbook's
anti-patterns*, the line before it, and its ADR rule.

## 8. Agent files

Read whole: `knowledge/backbone-ideas/agent-files.md`, beside
`knowledge/problem-domain-ideas/keeping-knowledge/agent-files-in-keeping-knowledge.md`
and
`knowledge/problem-domain-ideas/cbc-backend-design/agent-files-in-cbc-backend-design.md`.

**L1.** Keeping knowledge, §2, *What the work showed*, and the
Backbone Idea's §2, *What agent files are for*.
- Quote: "The Entry File grew to 98 lines, split across two files, with
  three copies of one rule that disagreed." And the Backbone Idea's:
  "Each Problem Domain Idea gives the evidence its own work showed."
- Question 1: the evidence of a failure, an account, kept in the body
  by the Backbone Idea's rule; H0's case.
- Recommendation, as H0's ending: keeping knowledge's §2 goes, and
  the sections after it move up one; the case is named in the
  Backbone Idea's header sources, with its record, the
  agent-arrangement manual in git at bd6941d6, What it is for; the
  Backbone Idea's §2 says its header names the evidence.
- Ending: fixed as recommended, on the reviewer's word.

**L2.** CBC backend design, §2, *At birth*.
- Quote: "Every Backend Repo has been born with its agent files so far,
  and works by them from its first session."
- Question 1: a report of what has happened, a record; the rules
  above it say what holds.
- Recommendation: the sentence goes.
- Ending: fixed as recommended, on the reviewer's word.

**L3.** CBC backend design, §3, *The Entry File*.
- Quote: "CBC Run 3, a Backend Repo when Backend Repos were called CBC
  Runs, moved its Entry File there. It was a rename alone, with no
  line changed, and the tool read it at the new address from the next
  session."
- Question 1: an account. The fact it shows, that the tool reads an
  Entry File in the agent's folder, is the Tool Binding's: it lists
  `CLAUDE.md` "at the root or under `.claude/`".
- Recommendation: the story moves to the header's first sources, as
  the reason for the rule; the rule and its reason, every agent file
  in one place, stay.
- Ending: fixed as recommended, on the reviewer's word.

Checked and standing: keeping knowledge's §3 to §5 and CBC backend
design's §4 and §5 each hold what differs: where the Entry File sits,
when it is read again, what the Decisions Log holds, the operator's
file tracked, and Output Shapes.

## 9. Commit messages

Read whole: `knowledge/backbone-ideas/commit-messages.md`, beside
`knowledge/problem-domain-ideas/keeping-knowledge/commit-messages-in-keeping-knowledge.md`
and
`knowledge/problem-domain-ideas/cbc-backend-design/commit-messages-in-cbc-backend-design.md`.
Each idea's §3 was rewritten to its rule alone at stage 3.

**M1.** Both ideas' §3, *When subjects are counted*.
- Quote: "counts its subjects by script at each Plan Step's close. One
  past 70 characters is the reviewer's [the human's] to keep or
  rewrite".
- Question 2: the same in both Problem Domains. The Backbone Idea's
  §3, *The subject*, leaves where the check runs to each Problem
  Domain Idea, and both give one answer.
- Recommendation: the Backbone Idea's §3 says the check runs at each
  Plan Step's close; both §3 go, the sections after them moving up
  one; the layers document's two rows drop "subjects counted at each
  Plan Step's close". Our commit-messages understanding text points
  at keeping knowledge's §3 for it, and points at the Backbone Idea's
  §3 instead, in an agent follower.
- Ending: fixed as recommended, on the reviewer's word.

**M2.** CBC backend design, §4, *The stop, with nobody watching*.
- Quote: "The stop at each commit reaches it as text, and no
  Enforcement Gate holds it. It held: CBC Run 3 declined a permission
  gate, and held forty-four commits on the stop's sentence alone
  (ADR-0038, 1f)."
- Question 4: the title overstates, as H4 found.
- Question 2: "reaches it as text, and no Enforcement Gate holds it"
  is the Backbone Idea's (`knowledge/backbone-ideas/commit-messages.md`
  §5, *Commit on the word*).
- Question 1: CBC Run 3's forty-four commits are an account, its
  source already in the header, ADR-0038, 1f.
- What is left, that the Maintainer Repo cannot see the agent work, is
  how an agent works, in CBC backend design, §2's.
- Recommendation: §4 goes whole; the layers document's row drops
  "the stop with nobody watching". No text points at §4.
- Ending: fixed as recommended, on the reviewer's word; the case
  stays among the header's sources, as what the stop held.

Checked and standing: both ideas' §2, the signal in the scope here
and in the type in a Backend Repo.

## 10. One home

Read whole: `knowledge/backbone-ideas/one-home.md`, beside
`knowledge/problem-domain-ideas/keeping-knowledge/one-home-in-keeping-knowledge.md`
and
`knowledge/problem-domain-ideas/cbc-backend-design/one-home-in-cbc-backend-design.md`.

**N1.** CBC backend design, §2, *What the work showed*.
- Quote: "CBC Run 3 … told one Plan Step's story in four records … The
  rule against it had been written from the start, in the Maintainer
  Repo's manual on records, and the story was still told four times."
- Question 1: evidence in the body, H0's and L1's case.
- Recommendation, as L1: §2 goes, and the sections after it move up
  one; the case is named in the Backbone Idea's header sources, with
  its records, the facts-in-sync manual in git at 0f525a7d, What it
  is for, and CBC Run 3's RETRO D1; CBC backend design's header drops
  it from its own sources. No Living Text names CBC backend design's
  §3 to §5 by number.
- The follower: the Backend Kit's one-home understanding text,
  `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/one-home/understanding.md`,
  gives the case as the reason the rule loads in every session, and
  points at §2. Its sentence stays, pointing at the one home Backbone
  Idea whole, "(one home, kept in the Maintainer Repo)", whose header
  now names the case. A Backend Kit file, so the next delivery
  carries it.
- Ending: fixed as recommended, on the reviewer's word.

Checked and standing: keeping knowledge's form of a Fact Reference,
its numbering of parts, its Change Walk and where it raises a
disagreement; CBC backend design's ids as Fact References, what a
Backend Repo may cite, and its disagreement settled by a Copy Change.

## 11. Visual comparison

Read whole: `knowledge/backbone-ideas/visual-comparison.md`, beside
`knowledge/problem-domain-ideas/keeping-knowledge/visual-comparison-in-keeping-knowledge.md`
and
`knowledge/problem-domain-ideas/cbc-backend-design/visual-comparison-in-cbc-backend-design.md`.

**O1.** Keeping knowledge, §4, *The case of 2026-09-18*, weighed
again, as the gate asks.
- Quote: "On 2026-09-18, two Mermaid dialects failed only when
  rendered. … The answer that won one requirement that day was a
  table. … So the comparison's subject is a question".
- Placed by the visual-comparison manual's Plan Step's decision A
  (devlog 2026-11-27, late night), before H0 was decided here.
- Question 1: a lived case, the reason for the Backbone Idea's rule
  that a comparison's subject is a question (§2, *What a comparison
  is*); H0's, L1's and N1's case.
- Recommendation, as L1 and N1: §4 goes, and its open questions
  become §4; the case is named in the Backbone Idea's header, with
  its records, the visual-comparison manual's What it is for, in git
  at e8edf8f3, and ADR-0027 and ADR-0028; keeping knowledge's opening
  and header drop "the case"; the layers document's row drops "the
  case it came from". No text points at §4.
- Ending: moved, on the reviewer's word: decision A weighed again
  beside H0, and the case is the Backbone Idea's reason.

Checked and standing: keeping knowledge's §2 and §3, plain text with
no build step and the Mermaid trial; CBC backend design's §2, a
Backend Repo's own notations.
