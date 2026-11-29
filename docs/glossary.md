# Glossary

<!-- The list of Glossary Names: every thing this repo defines where rule 9 applies, named
     in two or more words, owner or kind first, each word capitalized,
     written exactly (.claude/rules/writing.md, rule 9). A lowercase word is English. One entry per Name: the
     Name in bold, then what it means in plain words, and, where a
     manual or a model owns the thing, a Fact Reference to it; the
     home defines, the entry points. A Name is added in the commit
     that first uses it; an entry goes when its thing does, but the
     Name of a thing gone that a text still uses stays, its Fact
     Reference to its home's last state in git, until no text uses
     it. A word
     whose English meaning is ours has no Name and no entry. A
     convention is named in one of three ways: by its path in
     backticks; by its word with its kind word, the exchange manual;
     or by its Name, the Exchange Convention. Never by the bare
     word. Entries sit in
     groups by what they name; a new Name goes in its group, after
     the Names it uses. The concept's, the method's and the stack's
     Names are written once, in the file each group delivers, and
     read there; their groups here point at it. A Name that file
     delivery/container/docs/glossary/container.md also lists is
     shared: its entry there follows this one, from the CBC Run's
     side.
     Why it is as it is: (.claude/understanding/writing.md §3, Rule 9
     and the glossary). -->

The Names used in this repo, each pointing at the home that defines
its thing. A CBC Run keeps a glossary of its own, and receives the
delivered files below.

## The repositories

- **Concept Repo** — the Tiers Model's word for any concept's
  repository (`docs/models/tiers.md` §2.2, *Concept Repos*).
- **Run Repo** — the Tiers Model's word for any repository born from
  a Concept Repo to try it (`docs/models/tiers.md` §2.3, *Run Repos*).
- **Concept Garden** — the folder that holds the Concept Repos
  (`docs/models/tiers.md` §2.2, *Concept Repos*).
- **Concept Deliverer** — this repo: the Concept Repo of correctness
  by construction, holding the Master Copy of every file a CBC Run
  receives (`docs/models/tiers.md` §2.2, *Concept Repos*).
- **CBC Run** — a Run Repo of this concept: a separate repository
  that builds a real system with what this repo gave it, blind to
  its Concept Deliverer (`docs/models/tiers.md` §2.3, *Run Repos*). Named by
  its number: CBC Run 6.
- **Newborn CBC Run** — a CBC Run at its birth, from its Pure Seed
  until its agent finishes the CBC Run Birth. It holds what the Pure
  Seed put there, one Delivery Pin included, and no earlier state.
- **Convention Seat** — a side a convention has, this repo's or a
  CBC Run's (`docs/conventions/conventions/` §2.4, *The seats*).

## Between them

- **Master Copy** — the Concept Deliverer's copy of a file; a CBC Run
  holds copies of it (`docs/conventions/exchange/` §1, *What cannot change*, fact 3, in git at `cd521300`).
  Today's exchange's, kept while a text uses it (ADR-0091).
- **Read-Through Commit** — the CBC Run's own commit the Concept
  Deliverer last read up to, one of the two numbers a CBC Run
  records for a delivery (`docs/conventions/exchange/` §2.2, *The CBC Run*, in git at `cd521300`).
  Today's exchange's, kept while a text uses it (ADR-0091).
- **Delivery Pin** — the Concept Deliverer's commit a CBC Run's
  copies equal, but for their *Decisions* footers. It is the second
  of the two numbers a CBC Run records for a delivery, beside the
  Read-Through Commit (`docs/conventions/exchange/` §2.2, *The CBC Run*, in git at `cd521300`).
  Today's exchange's, kept while a text uses it (ADR-0091).
- **Delivery Note** — the text beside a delivery: what changed since
  the CBC Run's Delivery Pin, and a verdict on everything the CBC Run
  asked (`docs/conventions/exchange/` §3.7, *The Delivery Note*, in git at `cd521300`).
  Today's exchange's, kept while a text uses it (ADR-0091).
- **Delivery Staging** — a delivery as it arrives in a CBC Run's
  `temp/`: the files and their Delivery Note, in a directory named for
  our commit (`docs/conventions/exchange/` §3.1, *Delivery Staging*, in git at `cd521300`).
  The act is "stage a delivery", by the reviewer or by the agent when
  told to; the verb names its object, since git's verb is the same
  word. The CBC Run does nothing until it has happened.
  Today's exchange's, kept while a text uses it (ADR-0091).
- **Delivery Take** — the CBC Run's act: moving delivered files from
  `temp/` into place and recording the Delivery Pin
  (`docs/conventions/exchange/` §4, *The Delivery Take*, in git at `cd521300`).
  Today's exchange's, kept while a text uses it (ADR-0091).
- **Receipt Branch** — a branch holding a delivery as it arrived,
  never merged: the Pure Seed's `birth-seed`, its Delivery Pin in each
  commit's subject, or one a CBC Run cuts at its Delivery Take, named
  by the Delivery Pin, so the next diff of its edits is exact (`docs/conventions/exchange/` §4,
  *The Delivery Take*, step 3, in git at `cd521300`; `delivery/installs/pure-seed.md`).
  Today's exchange's, kept while a text uses it (ADR-0091).
- **Delivery Fill** — text one group writes at Delivery Staging into
  a marked place in another group's file, the playbook's Plan Steps
  into `PLAN.md`; the only delivery that is not a copy
  (`docs/conventions/exchange/` §3.4, *One group per file*, in git at `cd521300`).
  Today's exchange's, kept while a text uses it (ADR-0091).
- **CBC Run Ask** — a line in a CBC Run's backlog, under *To the
  deliverer*, asking us for a verdict: on an edit to a copy, a file
  it offers, or a question. Every CBC Run Reading lists each
  (`docs/conventions/exchange/` §5.1, *When a copy may be edited*, in git at `cd521300`).
  Today's exchange's, kept while a text uses it (ADR-0091).
- **CBC Run Reading** — the Concept Deliverer reading a CBC Run
  since it last read it, and the text that records what it found
  (`docs/conventions/exchange/` §6.3, *The CBC Run Reading*, in git at `cd521300`).
  Today's exchange's, kept while a text uses it (ADR-0091).
- **Record Harvest** — us reading a CBC Run's records and changing
  our Master Copies from what it learned
  (`docs/models/tiers.md` §3.3, *Upward harvest*, in git at `c658a068`).
  Today's exchange's, kept while a text uses it (ADR-0091).
- **CBC Run Birth** — the making of a CBC Run from this repo at one
  Delivery Pin, and the first state it leaves
  (`docs/models/tiers.md` §3.1, *Downward delivery*).
- **Pure Seed** — the procedure that makes a CBC Run Birth from this
  repo alone: `delivery/installs/pure-seed.md`.
- **CBC Run Briefing** — the text put in a Newborn CBC Run's `temp/`
  before it starts that says what it is to build
  (`.claude/approaches-on-trial/auto-run.md`, *Stages*).
- **CBC Run Hand-off** — the text beside it that says how it is to
  work (`.claude/approaches-on-trial/auto-run.md`, *Stages*).
- **Container Group** — the group of files every CBC Run receives,
  its records and working arrangement: `delivery/container/`
  (`docs/conventions/exchange/` §3.3, *A group's place in the tree*, in git at `cd521300`).
  Today's exchange's, kept while a text uses it (ADR-0091).
- **Method Group** — the group that carries the method, its Agent
  Skills and Output Shapes: `delivery/method/`
  (`docs/conventions/exchange/` §3.3, *A group's place in the tree*, in git at `cd521300`).
  Today's exchange's, kept while a text uses it (ADR-0091).
- **Stack Group** — the group for one stack, swapped with the stack:
  `delivery/spring-postgres/`
  (`docs/conventions/exchange/` §3.3, *A group's place in the tree*, in git at `cd521300`).
  Today's exchange's, kept while a text uses it (ADR-0091).

## Kinds of text

- **Canonical Description** — how we understand a thing today,
  written down: the concept, an Idea Model, a Convention Manual
  (`docs/models/idea-to-output.md` §2, *The kinds*). It
  may be wrong or incomplete. It is the one that counts regardless.
  What derives from it applies it and does not explain. One rule for
  all of them (`knowledge/backbone-ideas/one-home.md` §7, *What stands on a text*);
  they differ at the edges (ADR-0039). It changes only for a reason
  that is recorded.
- **Idea Model** — the top Canonical Description of a chain of
  texts: an idea any repo can adapt, its rules varying by repo. Each
  repo adapts it in a Convention Manual of its own
  (`docs/models/idea-to-output.md` §2, *The kinds*, and §5, *An Idea
  Model and a concept*). A particular one is named by its name: the
  Tiers Model, the Idea-to-Output Model.
- **Convention Manual** — a convention's Canonical Description, at
  `docs/conventions/<name>/README.md` (`docs/conventions/conventions/`
  §2, *The Convention Manual*).
- **Exchange Convention** — the convention that was at
  `docs/conventions/exchange/`, in git at `cd521300`: everything that passes between the
  Concept Deliverer and a CBC Run. The one convention with a Name of
  its own; the others are named by path or with their kind word.
  Today's exchange's, kept while a text uses it (ADR-0091).
- **Made Usable** — what a body of text becomes in the delivery: the
  concept becomes the method, the conventions become the Container
  Group.
- **Work Approach** — how a piece of work is done. An Agent Skill or an
  Agent Rule is a Work Approach proven and placed; an Approach on
  Trial is not yet proven (`docs/models/idea-to-output.md` §2, *The kinds*).
- **Approach on Trial** — the written Work Approach to one kind of
  work, not yet proven, at `.claude/approaches-on-trial/<work>.md`.
  It is drafted during its first use, used again, and in the end
  placed into conventions or dropped:
  `.claude/approaches-on-trial/approach-evaluation.md`.
- **Output Form** — how an output is written, read while it is
  written: rules for the writing and the output's layout, together.
  A Work Approach (`docs/models/idea-to-output.md` §2, *The kinds*).
  A particular one is named by its owner: the Plan Step Form. A
  record's Output Form sits in the record itself: its header comment,
  or a Record Stub's headings. A Convention Manual's and a CBC Run Reading's are
  Agent Rules today; whether they become Output Shapes is held on the
  rewrite's map (`temp/rewrite-map.md` §8, *Items from TODO*).
- **Output Shape** — a presumed output, written from outputs that
  exist, and read only at a Plan Step Gate to check what was made
  (`knowledge/backbone-ideas/output-shapes.md` §1, *Its Defined Terms*). A particular one is named by its
  output: the Enemy Collision Kill Shape, the Invariant Slice Record Shape. Not an Output
  Form, which is read while writing.
- **Entry File** — the file the tool loads at session start, before
  the first task: `CLAUDE.md` here, and in every CBC Run
  (`knowledge/backbone-ideas/how-an-agent-works.md` §3.1, *The Ambient Channel*).
- **Local Map** — a directory's `README.md` that says how the parts
  of that area relate (`knowledge/backbone-ideas/records.md` §1, *Its Defined Terms*).
- **Agent Rule** — a file under `.claude/rules/`, loaded into the
  agent by path or in every session
  (`knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms*). A
  numbered line inside one is named by its owner and number:
  "one-home rule 3", "writing rule 6". The kinds in use: a Local
  Rule; a Paths Rule; and Claude Code's permission and deny rules,
  its own words
  (`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/claude-code-tool-binding/understanding.md` §4, *Permission rules*).
- **Local Rule** — a rule written in the Entry File's *Local rules*
  slot, true of this project only
  (`knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms*).
- **Paths Rule** — an Agent Rule with a `paths:` list, loaded when a
  file it names is touched
  (`knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms*).
- **Agent Skill** — a file under `.claude/skills/<name>/`, its
  `SKILL.md` and what it references, read when its moment comes
  (`knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms*). Always written with its
  kind, the commit-plan Agent Skill
  (`docs/conventions/conventions/` §1.5, *Naming a Work Approach*).
- **Agent Skill Template** — a file under an Agent Skill's `templates/`, copied
  and filled by the project, never edited in place
  (`docs/conventions/exchange/` §5.8, *Agent Skill Templates*, in git at `cd521300`).
  A particular one is named by its file: `templates/registry.md`.
  Today's exchange's, kept while a text uses it (ADR-0091).
- **Record Stub** — a record as it is born: the shipped file with its
  header comment and headings, which a project fills from its first
  entry on. The Backend Kit holds one per record, each named by
  its record; the plan's and the glossary's still sit in the Container Group
  (`knowledge/problem-domain-ideas/cbc-backend-design/records-in-cbc-backend-design.md` §1, *Its Defined Terms*).
- **Hygiene Base** — the stack-agnostic hygiene files every repo
  gets, correct for a records-only one; a Stack Overlay is appended
  below each one's marked line (`knowledge/backbone-ideas/repo-hygiene.md`
  §1, *Its Defined Terms*).
- **Stack Overlay** — the stack's part of the hygiene files, appended
  below the Hygiene Base's marked line: the `.part` files under
  `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/repo-hygiene/`, one directory per stack (`knowledge/backbone-ideas/repo-hygiene.md` §1, *Its Defined Terms*).
- **Decisions Log** — a CBC Run's `.claude/decisions.md`, where its
  agent records the decisions about its own setup; ours is the same
  file here (`knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms*).
- **Repo Tag** — the letters a repo's decisions carry when cited from
  another repo, CBC for this one
  (`knowledge/backbone-ideas/records.md` §1, *Its Defined Terms*).

## How texts tie

- **Glossary Name** — the name of a thing this repo defines: two or
  more words, owner or kind first, each capitalized, written
  exactly; what this file lists
  (`.claude/understanding/writing.md` §1, *Its Defined Terms*).
- **Living Text** — text kept true as things change: every text
  here but history, which records what was true then
  and is never updated (`knowledge/backbone-ideas/one-home.md` §1, *Its Defined Terms*).
- **Fact Reference** — what a line carries when it relies on a fact
  written elsewhere: the address of the fact's home, its path,
  section and title, in parentheses
  (`knowledge/backbone-ideas/one-home.md` §1, *Its Defined Terms*; its form here:
  `knowledge/problem-domain-ideas/keeping-knowledge/one-home-in-keeping-knowledge.md` §2, *Writing a Fact Reference*).
- **Chain Link** — a relation from a lower text to the upper one it
  relies on: stands on, points, governs, written from
  (`docs/models/idea-to-output.md` §3.1, *The four Chain Links*). A
  Fact Reference is narrower: it writes down one kind of Chain Link,
  points.
- **Foundation Line** — the line by which a file names the one thing
  the whole of it stands on: its Canonical Description, or the
  practice it was written under. An Agent Skill, an Agent Rule, an Output
  Shape and a Convention Manual standing on an Idea
  Model carry one, but for one whose understanding sits in
  `.claude/understanding/`; a line that uses a part of a document carries a
  Fact Reference to that part instead
  (`docs/conventions/conventions/` §1.3, *The Foundation Line*;
  `knowledge/backbone-ideas/one-home.md` §7, *What stands on a text*).
  Not *source*: that was a CBC Run's word for the Concept Deliverer, and is not
  ours.
- **Change Walk** — what a change to a Canonical Description sets
  off: the greps for its path and its name, and the re-read of each
  line they find
  (`knowledge/problem-domain-ideas/keeping-knowledge/one-home-in-keeping-knowledge.md` §1, *Its Defined Terms*).
- **Foundation Check** — the check before a commit is staged that
  runs the Change Walk and settles each disagreement it finds, our
  Agent Rule `.claude/rules/foundation-check.md`
  (`.claude/understanding/foundation-check.md` §1, *Its Defined Terms*).

## The work

- **Plan Step** — one piece of `PLAN.md`'s work, a CBC Run's or ours
  (`knowledge/backbone-ideas/records.md` §1, *Its Defined Terms*).
  What makes work a Plan Step here is the Plan Step Form in our
  `PLAN.md` (ADR-0057). Named by its number in its plan: Step 0.
- **Agent Skill Stage** — one phase of an Agent Skill, numbered, and
  named by its Agent Skill outside it: the cbc-slice Agent Skill's
  Stage 3, the cbc-framing Agent Skill's Stage 2. A Plan Step's Now line names the Agent Skill
  Stage it is in. How an Agent Skill names them is the conventions manual's
  (`docs/conventions/conventions/` §1.4, *Agent Skill Stages*).
- **Approach on Trial Stage** — one phase of an Approach on Trial, numbered
  the same way (`.claude/approaches-on-trial/approach-drafting.md`,
  *Stages*).
- **Refinement Layer** — a set of files the refinement lists together
  (`.claude/approaches-on-trial/refinement.md` §1.1, *The refinement's words*).
- **Refinement Round** — the Finding Kinds whose fixes do the same to
  the text, read together
  (`.claude/approaches-on-trial/refinement.md` §1.1, *The refinement's words*).
- **Finding Kind** — one rule the refinement reads against, and the
  findings it makes
  (`.claude/approaches-on-trial/refinement.md` §1.1, *The refinement's words*).
- **Commit Set** — a body of work that needs more than one commit,
  planned as commits before it starts, reviewed as they land, and
  closed (`knowledge/backbone-ideas/commit-sets.md` §1, *Its Defined Terms*).
- **Commit Plan** — a Commit Set's list of commits, agreed before the
  first lands, in one file at the repo's root, deleted at the close
  (`knowledge/backbone-ideas/commit-sets.md` §1, *Its Defined Terms*).
- **Plan Step Gate** — a Plan Step's exit criteria: facts that can be
  checked, written when the Plan Step opens; it is done only when
  every one is true (`knowledge/backbone-ideas/records.md` §1, *Its Defined Terms*; the Plan Step
  Form in our `PLAN.md`).
- **Conversation Memory** — the talk that shaped a TODO item, kept
  beside it in `TODO-CONVERSATION-MEMORY.md`: what was asked, the
  options weighed, what was said for and against. It decides
  nothing; it is read when the item is worked
  (`.claude/understanding/conversation-memory.md` §1, *Its Defined Terms*).

## How an agent works

- **Ambient Channel** — text that reaches the agent at session start,
  before the first task: the Entry File and what it loads
  (`knowledge/backbone-ideas/how-an-agent-works.md` §3.1, *The Ambient Channel*).
- **Pulled Channel** — a file the agent reads because it decided to
  (`knowledge/backbone-ideas/how-an-agent-works.md` §3.2, *The Pulled Channel*).
- **Pushed Channel** — text put in the agent's context at a moment it
  did not choose: a task type matches, an event occurs
  (`knowledge/backbone-ideas/how-an-agent-works.md` §3.3, *The Pushed Channel*).
- **Told Channel** — what a human says in the session
  (`knowledge/backbone-ideas/how-an-agent-works.md` §3.4, *The Told Channel*); told to a CBC Run, a warning a
  human hands its agent after its own work missed it
  (`knowledge/problem-domain-ideas/cbc-backend-design/how-an-agent-works-in-cbc-backend-design.md` §2, *Seen only at read-back*).
- **Observed Channel** — the results of commands the agent runs: file
  contents, search hits, test output
  (`knowledge/backbone-ideas/how-an-agent-works.md` §3.5, *The Observed Channel*).
- **Installed Channel** — files that work by existing, such as
  `.gitignore`, and deliver nothing to the context window
  (`knowledge/backbone-ideas/how-an-agent-works.md` §3.6, *The Installed Channel*).
- **Enforcement Gate** — a check outside the text that turns "should"
  into "cannot": a hook, CI, a human review
  (`knowledge/backbone-ideas/how-an-agent-works.md` §6, *The Enforcement Gate*).
- **Tool Binding** — the mechanisms one tool gives the channels and
  the Enforcement Gate, written by the repo that uses the tool
  (`knowledge/backbone-ideas/how-an-agent-works.md` §8, *The Tool Bindings*).

## The concept and the method

Their Names are in `delivery/method/docs/glossary/method.md`.

## The stack

Its Names are in `delivery/spring-postgres/docs/glossary/stack.md`.
