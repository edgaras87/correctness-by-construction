# TODO

<!-- Add items the moment they're discovered, so nothing has to be held in memory.
     Triage when closing a Plan Step. Delete from "Later" freely: deleting an
     idea you'd re-derive anyway costs nothing.
     Rule: an inline TODO:/FIXME: anywhere in the work must reference an
     item here.
     Open work only: a closed item goes, since the devlog, the ADRs
     and git already say what closed. Known issues take the form
     their heading names. Every other item takes one form:

     - [ ] <What to do or decide.> (<date>, <who raised it>)
           Context: <why it holds, true today — eight lines at most>.
           Ideas: <optional — how it might be handled, a line each>.
           Trigger: <the moment it is due>.
           See: <the devlog entry, ADR or commit with its story;
                its section in TODO-CONVERSATION-MEMORY.md, if any>.

     The story goes in that session's devlog entry when the item is
     added, and See points at it. An item that is its story's only
     home keeps it and has no See. Ideas are noted as they come and
     weighed only when the item is due. Each is then taken, extended
     or declined, and the verdict goes with the work. The talk that shaped an item may sit in
     TODO-CONVERSATION-MEMORY.md. When See names its section, it is
     read before the Ideas are weighed (TODO-CONVERSATION-MEMORY.md,
     its header comment). When an item changes, rewrite
     it true for today. Never stack a dated update on it: the
     change's story is the devlog's.
     Why the form is as it is: (records, in keeping knowledge,
     knowledge/problem-domain-ideas/keeping-knowledge/records-in-keeping-knowledge.md;
     and records, knowledge/backbone-ideas/records.md §7, The backlog). -->

## Now (due while the open Plan Step runs)

## Next (each due at its trigger)

- [ ] Rewrite today's Maintainer Repo into the layers model, by the
      map (2026-11-26, the reviewer).
      Context: every text, this repo's own included, is unpacked part
      by part, each part to its layer, and goes once all it holds has
      landed or been judged not needed (ADR-0082, decision 2). The map
      gives each text's parts, their layers and the texts it needs
      first (`temp/rewrite-map.md` §9, *Every text*), the shared
      questions decided (§10, *Shared questions*), and the TODO items
      that land with a text (§8, *Items from TODO*).
      Ideas:
      - the order by §9's *Needs first*: first the texts that need
        none, such as the visual-comparison manual and the Agent
        Model;
      - one Plan Step per idea, as change was done;
      - each Plan Step on a branch: shipped files move.
      - at a Plan Step's opening, before its gate, each planned part is
        checked against the source by subject: the layers document
        planned "what one piece of agent work is", which the Agent
        Model does not hold, and a TODO Idea put *At the gate* in the
        nearest text, not its subject's (2026-11-27, the Agent Model's
        Plan Step).
      - a text that goes in parts keeps its section numbers: a part
        that leaves keeps its heading and one line pointing at its
        new home, so no pointer elsewhere changes until the text goes
        (2026-11-27, the Idea-to-Output Model's Plan Step).
      - at a Plan Step's opening, the part check also asks which rules
        govern each text once it moves: an Agent Rule or Agent Skill
        given an understanding text comes under the defined-terms Agent
        Rule, with a Borrow Table and its twins replaced. The gate
        planned pointers alone, and stage 4 grew (2026-11-27, the
        facts-in-sync manual's Plan Step).
      - at a Plan Step's opening, a decision that says what each Problem
        Domain Idea will hold is checked against each Problem Domain's
        own sources before the gate is written: decision B said both
        hold to plain text, and CBC backend design's sources left it to
        the Backend Repo (2026-11-27, the visual-comparison manual's
        Plan Step, decision D).
      - at a Plan Step's opening, a Problem Domain Idea is planned as
        what holds in its Problem Domain, never as what its repos
        lived; a lived case stays only as the reason for a line, in
        its header's first sources (2026-11-28, the commit-plan
        manual's Plan Step, decision C).
      - a Backbone Idea's evidence, a case seen in a Problem Domain's
        work, is named in that Backbone Idea's header sources, with
        its record, never in a Problem Domain Idea's body (2026-11-28,
        the Problem Domain Ideas' reread, H0, L1, N1 and O1).
      - a twin two Problem Domain Ideas share names its owner, by a
        Fact Reference in the follower (2026-11-28, the same Plan
        Step, J2 and K3).
      - an idea that borrows another's moment is its user, and may
        name it: agent files names the look back's close for the
        Entry File's re-reading, and records names it for the
        playbook's update (2026-11-28, the retrospective manual's
        Plan Step, P3 and its noticed fact).
      - when the last file of a kind loses its Foundation Line, the
        conventions manual's list of the kinds that carry one, §1.3,
        and the Foundation Check's step 1 change in the same work:
        records' Plan Step left both listing records from `3bb95746`
        until the writing manual's Plan Step (2026-11-28, `5ce2a33e`).
      - at a Plan Step's opening, a new idea's name says its subject,
        and a search for it finds the idea, not noise: "Writing" stood
        on 149 lines of Living Text, "plain writing" on 1 (2026-11-28,
        the writing manual's Plan Step, decision E).
      - at a Plan Step's opening, a text of the layers already written
        on the subject, from its own sources, is the main text: today's
        text is input, checked against it for what it missed, never
        brought in as a rule (2026-11-29, the exchange manual's Plan
        Step, decision F).
      - at a Plan Step's opening, the part check greps what points at
        each file planned to go: 45 lines in 25 shipped files pointed
        at the delivered-copies Agent Rule, found only at stage 4
        (2026-11-29, the same Plan Step, decision I).
      - a waiting text's trigger names the first moment it is needed:
        the Backend Kit's files first leave at a birth, before any Kit
        Update (2026-11-29, the same Plan Step, decision I).
      - at a Plan Step's opening, each fact a source holds is measured
        against the files that live by it before it is planned to land:
        of the conventions manual's 7 facts no text held, 4 were struck
        whole and 2 in part: 2 were false in our own Agent Skills and
        Agent Rules, and the rest never seen, said elsewhere, or resting
        on a struck one (2026-11-29, the conventions manual's Plan Step,
        decision C).
      - a new idea the map planned is weighed again once the part check
        shows what it would hold: the 7 facts were all agent files'
        subject, so no new idea was written (2026-11-29, the same Plan
        Step, decision A).
      - a Problem Domain Idea that keeps a source's words, so that
        nothing is lost, takes only the words that differ from its
        Backbone Idea, never the whole sentence: CBC design's backend
        case retold CBC design in 5 places, found by the idea reread
        (2026-11-29, the concept split's Plan Step, R2 to R6).
      - at a Plan Step's opening, the count of what a move breaks
        greps the paths that change, not the name: 79 lines named
        cbc-framing, and 6 held a path that moved, since the shipped
        files point at where it lands (2026-11-30, the cbc-framing
        Plan Step).
      - a word reworded in one Backend Kit file is first searched
        across the whole Backend Kit: "this repo" stood on 52 lines
        in 22 other files, "CBC Run" on 10 in 6, and 10 rewordings
        became a kit-wide sweep
        (2026-11-30, the same Plan Step, stage 1).
      - at a move's followers, what a moved file stops carrying, such
        as its Foundation Line, is grepped too, not only its path:
        TODO's count and ARCHITECTURE's rule row stood wrong from
        cbc-framing's move until cbc-slice's (2026-11-30, the
        cbc-slice Plan Step).
      - at a Plan Step's opening, each of the map's §8 rows whose
        "Lands with" names the text, or a folder or group that holds
        it, is raised as a decision: the row on Fact References into
        the concept was missed at cbc-framing's opening (2026-11-30,
        the cbc-slice Plan Step, decision 5).
      - a reason several Adapted Cases share lives in one
        understanding text, the first one their work uses, and the
        others point at it: infra-establish's holds why the stack's
        three are one stack's and why two carry files to copy
        (2026-11-30, the stack Plan Step, stage 2).
      - a decision that puts a question off is followed by a grep for
        the texts that say when it is decided: the layers' item 5 said
        `concept/`'s fate was settled at the stack's move, found only
        by the gate's read of the layers (2026-11-30, the stack Plan
        Step, decision 6).
      - a count written in a record says how it was measured: TODO's
        45 lines pointing at the delivered-copies Agent Rule stood
        against `git grep`'s 42 before the stack Plan Step, and no one
        could say which search gave 45 (2026-11-30, the stack Plan
        Step, stage 4).
      - before a Plan Step is chosen, the layer 3 folders of its texts
        are read: an Adapted Case may be half moved, its understanding
        text in layer 3 and its Instruction Text waiting in
        `delivery/`. The Output Shapes were called self-contained, and
        their Agent Rule was one of the waiting files' 8 (2026-12-01,
        the Output Shapes Plan Step's opening).
      - at a Plan Step's opening, a part placed by its subject away
        from its Adapted Case is checked against the layers' rule that
        an Adapted Case's texts sit together
        (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`
        §3.5, *Where each layer is kept*): the Output Shapes' folder
        broke it, found only at stage 4 (2026-12-01, the same Plan
        Step).
      - at a Plan Step's opening, each decision that changes what a
        text says asks where its reason will live once PLAN's Notes
        leave at the close: decision 2's reason, why a lesson for a
        Kit Copy becomes a Copy Change, stood only in the Notes until
        stage 3 (2026-12-01, the retrospective pair's Plan Step,
        decision 6).
      - at a move's followers, when a file moves to a different seed
        commit, the birth's step 7 prompt and its step 6 check, which
        list what each holds, are read too: the prompt had not named the
        shapes-lifecycle Agent Rule since the Output Shapes moved
        (2026-12-01, the same Plan Step, decision 7), and the check has
        left out what moved since, found only at the visual-comparison
        Agent Skill's Plan Step (2026-12-01).
      - a move's pointer check greps the old folder too, not only the
        old file: TODO's rename item said the three noun-named Agent
        Skills ship in `delivery/container/.claude/skills/`, untrue
        since the visual-comparison Agent Skill's move, and found only
        at the commit-messages Agent Skill's opening (2026-12-01).
      - a Plan Step that empties a shipped folder runs the Pure Seed
        whole into a scratch folder, not only its copy lines: with
        delivered-copies gone the container made no `.claude/rules/`,
        and the second seed commit failed, found only by the whole run
        (2026-12-02, the waiting files' Plan Step, stage 6).
      - when a text goes, the opening greps the names it defined, not
        only its path: 32 lines named delivered-copies, and 3 more
        rested on its section *To the deliverer*, found only at stage 4
        (2026-12-02, the same Plan Step).
      - when a shipped file moves into layer 3, its Plan Step checks
        that its landing path in a Backend Repo is under
        change-a-kit-copy's `paths:`, or adds it in the same work. 11
        shipped files land outside them, by `git ls-files delivery`:
        the approach-drafting file, since moved as cover-new-work, the container's
        `PLAN.md`, the glossary index and three glossaries, and the 5
        concept chapters; the playbook's Plan Steps are filled into
        `PLAN.md` (2026-12-02, the Kit Copy list's Plan Step's
        opening).
      - when a Plan Step changes how a thing is told apart, the
        opening greps every Adapted Case that picks it out, our own
        included, not only the texts its item names: read-copy-changes
        told a Kit Copy by folder, found only at stage 4 (2026-12-02,
        the Kit Copy list's Plan Step, decision 10).
      - when part of a repeated comment goes, the opening asks what
        rule the rest stands on: the Backend Kit's 15 Instruction
        Texts pointed at their understanding text with no rule behind
        it, found by the reviewer's question at stage 3 (2026-12-02,
        the same Plan Step, decision 8).
      - at a Plan Step's opening, a part of the old way that the work
        meets is first checked against the idea the layers already
        hold for its subject: a Backend Repo's glossary looked like a
        question of its own, and Defined Terms, in both Problem
        Domains, already answered it (2026-12-02, the glossaries Plan
        Step, decision 1).
      - when a Plan Step empties or removes a folder, its followers
        read `ARCHITECTURE.md`'s codemap too, not only `git grep` the
        names: its `delivery/` tree listed three folders the glossaries
        Plan Step emptied, found only at the Pure Seed Plan Step's
        stage 4 (2026-12-02).
      - at the rewrite's close, its Ideas on writing a new idea into
        the layers are weighed for New knowledge, in keeping knowledge
        (2026-12-02, the New knowledge Plan Step, decision 10).
      - before a Plan Step is chosen, each open row of the map is read
        against its file's header, not only checked for the file:
        11 record rows still read "open (QUESTION-1)" though their
        forms had landed at the project-recording Plan Step, and the
        next Plan Step was nearly opened on them (2026-12-02,
        `35424300`).
      Trigger: the map's Plan Step closed.
      See: devlog 2026-11-26, the map's Plan Step; ADR-0082.

- [ ] Bring the model of the layers of knowledge to what is enough
      to work by; then finish the change work by it; then bring
      today's Maintainer Repo into it; and keep it true from practice
      (2026-11-14, the reviewer).
      Context: the draft is two documents, placed by layer in
      `knowledge/` (ADR-0084): the layers in any Problem Domain, `knowledge/backbone-ideas/layers-of-knowledge.md`, and
      the Maintainer Repo's Problem Domain Idea of them,
      `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`. It is the minimum
      written where how to keep knowledge is not yet known, a trial:
      practice changes it, and the ideas around it, such as Change.
      Each document's §5 holds its open questions. Change, in keeping knowledge,
      §3, holds the open points of how a change travels,
      each beside its part's rules, with its trigger.
      Ideas:
      - the change work: its rules in Change, in keeping knowledge, §3,
        how each was chosen in the simulation; depth c at its trigger
        (its item);
      - a piece of work modeled at each layer, in a document of its
        own, starting from `cbc-concept/ideas/`, to see how ideas are
        kept at each layer;
      - today's Maintainer Repo brought in: its ideas, manuals and
        Agent Skills, each to its layer; a text goes once everything
        it holds has landed, or has been judged not needed (ADR-0082).
      Trigger: due now.
      See: `TODO-CONVERSATION-MEMORY.md` §35, *The layers of knowledge*.

- [ ] Simulate depth c, then bring the Change idea to it
      (2026-11-22, the reviewer).
      Context: depth c is a lesson that changes the idea above: a
      Problem Domain Idea at layer 2, or a Backbone Idea at layer 1.
      The survey of Change, in keeping knowledge, §3.4 holds a first
      guess: each text built on the idea is asked whether it still
      fits. It was never walked through Deliver the Kit Update and
      Take the Kit Update, nor drawn. Until it is, the first guess is
      worked by, and the judge-copy-changes Agent Skill stops at depth
      c and asks the human.
      Ideas:
      - layer 2 first, then layer 1, each walked against depth b as
        the simulation's §2 says, writing only what differs; its
        pictures by a visual comparison in the flow file;
      - then the Maintainer Repo's own new idea, a source the
        simulation's §2 leaves for later: only its start may differ;
      - questions likely met: whether other Backend Repos fall behind
        too; what the Update Note's why says; at layer 1, how far
        down the survey reaches (`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md`
        §3.4, *Act on the verdicts*, its *Open*);
      - the Adapted Cases the split writes follow what depth c
        changes, both halves (2026-11-24, the reviewer);
      - depth c is the first change that starts at an idea and must
        reach every text built on it. It answers the Backbone Idea
        Change's open question on such a change, first a guess: carried
        to all layers together (2026-11-24, the reviewer).
      - the Foundation Check is, for this repo's own change, the survey
        depth c asks before an idea above changes. What replaces it in
        the layers model is decided with depth c; until then it stands
        as it works (`.claude/understanding/foundation-check.md` §4,
        *What it stands for*; 2026-11-27, the facts-in-sync manual's
        Plan Step, decision B).
      - the idea's title gains its subject: "Change" alone does not
        say change of what. Candidates: "Knowledge change", "How
        knowledge moves". Its three files, and the 200 lines in 40
        files that point at them (by script, 2026-11-28), move with
        it (2026-11-28, the reviewer).
      Trigger: the first lesson judged at depth c, in a Backend Repo's
      reading.
      See: devlog 2026-11-22, the depth c item.

- [ ] Confirm the Common Ground Problem in the reviewer's words
      (2026-11-05, the reviewer; an item since 2026-11-19).
      Context: the problem is drafted in
      `temp/common-ground/common-ground-problem.md`, purpose first,
      and polished one insight at a time. The reviewer has not yet
      said it is right. Its §1 and §7 hold the goal of the whole
      knowledge work (ADR-0082).
      Ideas:
      - the problem as an idea of its own, which the layers model
        answers, the layers documents pointing up to it in one line
        as their purpose. A first guess, looked at again when due:
        how the idea looks, what goes, what stays, what changes and
        what is new. One shape met so far: its general part, the
        purpose, the five Knowledge Axes and most Failure Cases, a
        Backbone Idea; the Maintainer Repo's part, the Repo
        Responsibility, §2.2 and the Failure Cases between repos,
        its adaptation.
      Trigger: the rewrite of today's repo done, on the reviewer's
      word.
      See: ADR-0082; `TODO-CONVERSATION-MEMORY.md` §31, *Keeping what
      we know true*, in git at `60f692d`.

- [ ] Sort where common ground was lost, by cause, with counts
      (2026-11-05, the reviewer; an item since 2026-11-19).
      Context: two parts. First, the repo set against what the
      problem file says it is meant to keep, its §2.1: what it does,
      and what it does not; its descriptions of itself, such as
      `CLAUDE.md` and `ARCHITECTURE.md`, checked for intent written as
      if it were now (Failure Case 17). Then where common ground was
      lost: the devlog's "What context was missing" lines, the
      refinement's findings and the agent's memory notes.
      Ideas:
      - a sample sorted by the problem file's Failure Cases, so each
        gets its count; a failure none fits is a new Failure Case;
      - the sources as the closing Plan Step counted them: 18 devlog
        lines since October, 485 findings in round 3's close read,
        385 in the last read.
      Trigger: the Common Ground Problem confirmed.
      See: ADR-0082; `TODO-CONVERSATION-MEMORY.md` §31, *Keeping what
      we know true*, in git at `60f692d`.

- [ ] Draw two real cases side by side, and decide whether one fits
      both (2026-11-05, the reviewer; an item since 2026-11-19).
      Context: one case drawn and defined, as `cbc-concept`'s step
      drawings did one change; a second beside it, from outside this
      repo, such as a CBC Run, since the problem holds wherever a
      human works with an agent. Then it is decided whether one fits
      both, the two stay apart, or one general one is drawn. The
      layers model already answers part of it.
      Ideas:
      - the simulation's case, a Backend Repo's change, may be the
        first; the judged findings of CBC Runs 4, 5 and 6 may give
        the second.
      Trigger: where common ground was lost, sorted.
      See: ADR-0082; `TODO-CONVERSATION-MEMORY.md` §31, *Keeping what
      we know true*, in git at `60f692d`.

- [ ] Choose the way to keep what we know true, set against one home
      per fact (2026-11-05, the reviewer; an item since 2026-11-19).
      Context: the way is written with what it keeps true, what it
      lets go stale, and what one change costs. It answers the
      problem file's §7, *What would show it's solved*.
      Ideas:
      - not everything must stay true, since history cannot go stale;
      - check a text when it is about to be used, not by a sweep;
      - if this repo's rules steer the answers, the reviewer or the
        agent says so when it is felt, and the reviewer decides then.
      Trigger: two real cases drawn side by side.
      See: ADR-0082; `TODO-CONVERSATION-MEMORY.md` §31, *Keeping what
      we know true*, in git at `60f692d`.

- [ ] Decide what becomes of the branch `experiment-simulation-auto`
      (2026-11-19, the reviewer).
      Context: 9 commits on the simulation, of 2026-11-12, kept, not
      merged. 8 were taken onto `knowledge-2026-11-05`, now in main.
      The one left, `401e68b`, puts an "Its rules:" line under each
      part heading, pointing at the problem file's rules, which were
      cut on 2026-11-19 (`71dfe16`).
      Trigger: the reviewer's word.
      See: devlog 2026-11-12, the simulation made plain.

- [ ] Decide whether a Maintainer Kit should exist, for a new
      Maintainer Repo to be born from (2026-11-14, the reviewer).
      Context: one Maintainer Repo exists, so a kit would be written
      from one example and no repo would be born from it yet. The
      question and its facts are the draft's.
      Trigger: a second Concept Repo.
      See: `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §5, *Open questions*,
      "A kit for new Maintainer Repos".

- [ ] Decide how a second kit reuses the Backend Kit's group for
      keeping knowledge: a copy of its own, or one group both kits
      share (2026-11-24, the reviewer).
      Context: the steps a Backend Repo takes to change a Kit Copy and
      to take a Kit Update name nothing of backends; the simulation
      used nothing of them. Each Problem Domain has its own set at
      layer 3, never shared (ADR-0084, decision 5;
      `knowledge/backbone-ideas/layers-of-knowledge.md` §3.2, *The
      Problem Domain layer*, its **Rules**), so a copy is the way
      today. One shared group changes that rule.
      Trigger: the second Problem Domain that needs a kit.

- [ ] Design how a document is refined: a broad Adapted Case, an
      Output Shape read after the work, and how each corrects the
      other (2026-11-12, the reviewer).
      Context: the reviewer asks for a refinement by hand today, and
      the agent chooses the checks each time. On 2026-11-12 nine
      checks were run on `temp/common-ground/backend-repo-change-simulation.md`. An
      Output Shape is read after the work, and changes when an output
      differs from it (`knowledge/backbone-ideas/output-shapes.md` §4, *What an Output Shape is not*;
      §5, *Read only after the work*). One run on one document is
      not yet a form to derive from.
      Ideas:
      - the Adapted Case describes a refinement broadly, names no
        checks, and tells the agent to find them itself;
      - an Output Shape says what a refinement's report holds; the
        nine checks are its first draft;
      - the output holds what the Output Shape lacks: the Output
        Shape gains it;
      - the Output Shape holds what the output lacks: that check is
        run again;
      - the agent does not read the Output Shape before it works, or
        it becomes a list to tick;
      - the walk of one case through every part comes before the
        wording, since it changes what the text says;
      - which checks a script runs and which need a read by eye;
      - where the Output Shape is read is the item "Decide where
        small work is gated when it is too small for a Plan Step";
      - our own Output Shapes are the item "Decide whether our own
        forms become Output Shapes".
      Trigger: a second document is refined by the reviewer's ask.
      See: devlog 2026-11-12, the checks run on the simulation;
      `TODO-CONVERSATION-MEMORY.md` §34, *Refining a document*.

- [ ] Decide where small work is gated when it is too small for a
      Plan Step (2026-11-12, the reviewer).
      Context: an Output Shape is read at a Plan Step Gate, when the
      Plan Step closes (`knowledge/backbone-ideas/output-shapes.md` §5, *Read only after the work*).
      A document is refined inside a Plan Step, when it needs it, and
      that work is too small to be a Plan Step. So nothing reads its
      Output Shape. Any small work that needs a check at its end has
      the same gap.
      Ideas:
      - a Plan Step of its own;
      - separate work inside a Plan Step, with gates at its end: it
        looks like a Plan Step and is not one;
      - a Commit Set's close, which already says what diverged.
      Trigger: the item "Design how a document is refined" is worked,
               or other small work needs a check at its end.
      See: devlog 2026-11-12, a refinement's Output Shape;
      `TODO-CONVERSATION-MEMORY.md` §34, *Refining a document*.

- [ ] Sort the simulation of what passes between the repos, and drop
      it: `temp/common-ground/between-repos-simulation.md` (2026-11-10,
      the reviewer; sort and drop, 2026-11-23).
      Context: the simulation grew into designing the whole exchange,
      and was frozen after scenario 3: scenarios 0 to 3 written, 4 to
      8 not. The Common Ground Problem took one case instead: a
      Backend Repo changes a Backend Kit Copy. That case grew into the
      Change simulation and Change, in keeping knowledge, §3, which hold the
      draft's §5.2, steps 2 and 3, and §5.3. Its §5.0, an idea's repo,
      landed as the explore-project-idea Adapted Case, and its first
      use changed it (`.claude/understanding/explore-project-idea.md`;
      the first Exploration Repo's Plan Step, 2026-12-01). Two parts
      live only in the draft:
      - birth, §5.1: choosing the kit, the delivery and its separate
        check, the start, the first session's prompt, the cleanup.
        Change, in keeping knowledge, §3.2, points at it for the start;
      - 18 *Changed from today* findings, which the sorting of where
        common ground was lost needs, and two Failure Cases it noted
        that the problem file's §4 lacks: context from the Maintainer
        Repo written into a brief, and an agent reading the Maintainer
        Repo on disk.
      The draft goes once each part has landed, or is judged not
      needed (ADR-0082).
      Ideas:
      - its names for a repo and a kit of any kind of system, kept
        from before ADR-0086, as its header says: settled first;
      - birth as a case of its own, as the Copy Change became; Change,
        in keeping knowledge, §3.2 asks it for the delivery check
        writing the Backend Repo's register row, with the *settled
        snapshot* set to the start;
      - each *Open* field, with its trigger, lands with its part;
      - scenarios as checks: how the alert fires was to be decided
        once the simulation was done (2026-11-09, the reviewer);
      - the birth's branch: one option was chosen, a branch cut from
        main; the other, going on in the same branch, still needs a
        trigger to check and confirm it (2026-11-10, the reviewer).
      Trigger: the Common Ground Problem is finished.
      See: devlog 2026-11-10, the simulation frozen;
      `TODO-CONVERSATION-MEMORY.md` §31, in git at `60f692d`.

- [ ] Decide what a Backend Repo's reader gets in place of
      `concept/` (2026-11-08, the reviewer; narrowed 2026-11-30).
      Context: the concept itself is split, into CBC design and its
      backend case, and the five CBC Agent Skills are moved into
      layer 3, each standing on the backend case (2026-11-29 and
      2026-11-30, their Plan Steps). `concept/` stays shipped, kept as
      the two texts were written from it, and changes only when a term
      it uses changes in them (2026-12-01, the reviewer): the birth
      copies it to `docs/concept/`, and 43 lines in 13 shipped files
      name it, by `git grep` on 2026-11-30. A Backend Repo meets it
      first, and its run judges how CBC design is told to its
      readers. Whether it is retired is decided here
      (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`
      §3, *The layers*, the Backend Kit's item 5). No fact or step of
      the methods may be lost.
      Ideas:
      - what takes its place may be the case the layers leave open:
        an understanding text with no Instruction Text, such as the
        description of CBC system design for a Backend Repo's readers
        (the stack Plan Step, decision 6);
      - it may be the same text as CBC design, in CBC backend design,
        the layer 2 Problem Domain Idea, shipped to the reader
        (2026-12-01, the reviewer);
      - concept v2's release may carry it, since every CBC Run pins a
        concept version;
      - the same description may be the context an Exploration Repo
        gets delivered, when its project idea is to be built by CBC
        design, so exploring can run there in isolation (2026-11-30,
        the reviewer;
        `.claude/understanding/explore-project-idea.md` §7, *Open*,
        its first point).
      Trigger: the first Backend Repo's run shows how its readers take
      `docs/concept/`. The layers' question 2, what the Backend Kit
      holds, is answered from it
      (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`
      §5, *Open questions*) (2026-12-01, the reviewer).
      See: devlog 2026-11-08, CBC design beyond backends; devlog
      2026-11-29, the concept split; `TODO-CONVERSATION-MEMORY.md`
      §33, *CBC design beyond backends*.

- [ ] Rewrite the five CBC Agent Skills in today's plain style
      (2026-11-30, the reviewer, at the cbc-framing Plan Step's
      opening).
      Context: each moves into the Backend Kit's layer 3 word for
      word, changing only what its Plan Step's decisions need. Older
      text a Backend Repo reads is rewritten in work of its own
      (`.claude/rules/writing.md`, *Where it applies*). Five: the
      frame-the-system, build-the-next-slice, cbc-bootstrap, infra-establish and
      infra-serve Agent Skills, with their references.
      Ideas:
      - first, before any line of it is restyled, decide whether the
        worked example stays: `SKILL.md` sends the agent to it for
        what a stage's output looks like, and the method's 4 Output
        Shapes take their illustrations from it, near what
        `knowledge/backbone-ideas/output-shapes.md` §5, *Read only
        after the work*, forbids. If it goes, each fact it carries
        lands in an Agent Skill or reference, or goes on the
        reviewer's word, and the 4 Output Shapes take illustrations
        from real outputs (2026-11-30, the cbc-framing Plan Step's
        opening).
      - whether System Readiness, the checklist that must pass before
        each Invariant Slice, becomes an Adapted Case of its own: it
        stands between CBC Framing and the Invariant Slices, and four
        of the five Agent Skills use it. It sits inside the build-the-next-slice
        Agent Skill, as one of its references, unchanged (2026-11-30,
        the cbc-slice Plan Step's opening, decision 3). With it,
        whether CBC design, in CBC backend design, §7 says an
        Invariant Slice opens only on a running system with its real
        store, as READINESS-2 and 3 ask: neither idea names System
        Readiness (2026-11-30, the cbc-slice Plan Step's close).
      - with the worked example's fate, the two Agent Skill Templates
        that are README skeletons, `readme-prerequisites.md` in
        infra-establish and `readme-run-test.md` in cbc-bootstrap:
        forms the agent fills with its own words, which frame-the-system's
        understanding text §2 argues against. The other 7 are stack
        files a Backend Repo copies (2026-11-30, the stack Plan Step's
        stage 2).
      - the order: the rename item's sweep, if it has not run; then
        the worked example's fate; then each Defined
        Term the five use, checked against the Backend Kit's terms
        text; then the plain rewrite, so each line changes once
        (2026-11-30, the reviewer).
      Trigger: the last of the five moved into layer 3, so each line
      changes once.
      See: the item "Try a readability pass", for marks by the
      reviewer; `TODO-CONVERSATION-MEMORY.md` §36, *Restyling the CBC
      Agent Skills*.

- [ ] Check `cbc-concept` for ideas not yet taken in here, then drop
      it (2026-11-19, the reviewer).
      Context: the rebuild in `cbc-concept` ended (ADR-0082). The
      reviewer will not go back to it, but it holds ideas to consider
      once, among them ten in `cbc-concept/ideas/`, such as plan,
      gate, change and one home. The repo is kept only until this
      check.
      Ideas:
      - the reviewer reads it manually first; then the agent checks it
        for ideas not yet taken in here; then it is dropped.
      Trigger: what one piece of agent work is, written as an idea
      (`knowledge/backbone-ideas/how-an-agent-works.md` §11, *Open
      questions*, question 1).
      See: ADR-0082; ADR-0081.

- [ ] Try CBC design on the finished Common Ground Problem, beside
      the way chosen (2026-11-08, the reviewer).
      Context: the Common Ground Problem draft already reads in part
      as a CBC design: its purpose as a Falsifiable Promise, its
      Failure Cases as sources of adversity, its checks of being
      solved as how it could be falsified. It lacks System Guarantees
      and Structural Walls. Today's answer to stale text is detection:
      sweeps, and checks at each commit. The concept's split is done;
      the trial waits for a way chosen without CBC to compare.
      Ideas:
      - each change sorted first: a feature, or a change that touches
        a System Guarantee; only the second gets the full analysis;
      - if it holds, the Maintainer Repo's own Adapted Case of CBC
        design, with its instructions;
      - the risks seen: a Structural Wall is hard to build in text;
        part of the system is a person; the repo is judged by the
        concept it keeps.
      Trigger: the way to keep what we know true chosen (the item that
      chooses it).
      See: devlog 2026-11-08, CBC design beyond backends;
      `TODO-CONVERSATION-MEMORY.md` §33, *CBC design beyond backends*.

- [ ] Write the understanding of the agent's memory, and how it is
      checked (2026-11-07, the reviewer).
      Context: the agent keeps notes outside the repo, one folder for
      each project folder, its index loaded every session, each note
      read when it seems relevant. They are not in git, and the
      reviewer rarely reads them; how an agent works says the repo
      is the only durable memory (`knowledge/backbone-ideas/how-an-agent-works.md` §2, *The agent's parts*, §5, *Write-back*). A
      session-end check of them is on trial in `CLAUDE.local.md`.
      Ideas:
      - the kinds of note and where each belongs: the reviewer's
        working rules to `CLAUDE.local.md`, a fact of the repo to its
        records, a lesson about the agent itself to its memory;
      - the check compares names and dates with the last check's
        list: new, deleted, changed, unchanged; the first check sees
        every note as new; what changed inside a note shows only in
        the agent's own report, with nothing to compare against;
      - where the list lives: the devlog on trial, safe if lost, since
        every note then counts as new; or a home of its own;
      - a command to run the check at any moment, on memory, the chat
        or both, with or without the list: a full check without it;
        not named /context or /memory, which Claude Code already has;
      - git inside the memory folder, dropped: a second repo and
        commit rhythm against a risk not yet met.
      - the check by name and date finds only notes the agent edited;
        a note made stale by a change in the repo around it shows only
        in a full review, as on 2026-11-07, or when where common
        ground was lost is sorted.
      - names in the agent's memory: a Defined Term or a narrowed
        word in a note sits outside the repo, where no Borrow Table
        or collision search reaches it. From the glossary item,
        closed 2026-11-23.
      Trigger: the session-end item is decided, or the rewrite done,
      whichever comes first.
      See: `TODO-CONVERSATION-MEMORY.md` §32, *The agent's memory*.

- [ ] Try a multi-agent refinement of the Common Ground Problem
      (2026-11-07, the reviewer).
      Context: one agent edits a document from a snapshot: a fix in one
      place can break another unseen, as "level" did and as renames
      missed uses until a grep. A core agent, the only one that edits,
      would take reports from checker agents, ask the reviewer where a
      choice is theirs, apply, and re-check what each change touched,
      until a pass finds nothing new. Tried on one document first.
      Ideas:
      - split by rule, not by idea: one home, locked words, Defined
        Terms written whole, references, contradictions need the whole
        document; plain writing can be split by part;
      - a mistake is a breach of the document's own rules: its Defined
        Terms lead, the writing rules found, intent kept from today;
      - measure it against the three fresh reads: what it found, what
        it cost, whether it converged; one fresh read was about 40,000
        tokens, a run could reach half a million;
      - it may be one answer to the problem itself, a Knowledge Drift
        Repair by agents, close to layering v2's agent for each chain;
      - only then decide whether it becomes a rule, an Agent Skill or
        nothing; at milestones, not on every change.
      Trigger: the draft's renames done, in place of its fourth fresh
      read.
      See: `TODO-CONVERSATION-MEMORY.md` §31, *Keeping what we know
      true*, its part of 2026-11-06 and 2026-11-07, in git at `60f692d`.

- [ ] Land the writing rules found in the problem draft (2026-11-06,
      the reviewer).
      Context: writing `temp/common-ground/common-ground-problem.md` found rules the
      writing rule lacks, each in force there on trial: a plain word
      keeps one meaning in a text ("time", "place", "seat", "case",
      "kind", "level" each carried two). Writing rule 9 covers defined
      Names only. Three more it found are held in Defined Terms: an
      exact meaning gets a Name, defined at the start of a text that
      alone uses it; a definition names what it builds on by its Name,
      not its place (`knowledge/backbone-ideas/defined-terms.md` §4,
      *Where it is defined*); a Name is never shortened by sharing
      words with another, as in "Task and Session"
      (`knowledge/backbone-ideas/defined-terms.md` §3, *One meaning
      per Defined Term*). Found held at the writing manual's Plan
      Step, 2026-11-28, decision C.
      Ideas:
      - a check at the commit: does any word in this text mean two
        things?
      - a fifth rule found: a numbered thing is in parentheses when it
        is a pointer, "(Failure Case 15)", bare when it is the subject
        of its sentence, "In Failure Case 11 the text matches".
      Trigger: the rewrite's end, TODO's "Rewrite today's Maintainer
      Repo into the layers model, by the map".

- [ ] Write the birth Agent Skill while the first Backend Repo is born
      (2026-09-26, the reviewer).
      Context: Change holds birth's idea, and no Adapted Case runs it:
      for any Backend Repo, Change, in keeping knowledge
      (`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §4, *A birth*); what the Backend Kit adds, Change, in CBC backend design
      (`knowledge/problem-domain-ideas/cbc-backend-design/change-in-cbc-backend-design.md` §4, *A birth*). The Pure Seed, `delivery/installs/pure-seed.md`, holds
      only the steps that birth a CBC Run, and stays until this item
      (the exchange manual's Plan Step, 2026-11-29, decision B; the
      Pure Seed Plan Step, 2026-12-02). The Agent Skill is written from
      those two sections, and takes the Pure Seed's steps, never its
      idea. Then `pure-seed.md` goes, and ADR-0016's procedure of
      record moves. The first Backend Repo to be born is `prepaid-balance`, at `~/IdeaProjects/prepaid-balance`, its brief on main (`ARCHITECTURE.md` §2.5).
      Ideas:
      - first-time work on our side, so covered by the cover-new-work
        Agent Skill (ADR-0092).
      - the birth starts by choosing the kit from the brief's kind
        of project; with one kit, it checks the kit fits. No text
        says how yet (2026-12-01, the reviewer).
      - the whole Backend Kit goes to `prepaid-balance`, the stack
        included. The brief names no stack, and framing still chooses
        it; a stack Agent Skill not used gets the line "we do not use
        this" (2026-12-01, the reviewer).
      - a birth that delivers part of the Backend Kit: an open point
        of Change, in keeping knowledge, with its trigger
        (`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §4, *A birth*, its *Open*) (2026-12-02, the reviewer; moved there by
        the Pure Seed Plan Step).
      - a birth branch, cut from main, which holds the brief. The
        Backend Kit Copies are committed there as they arrived: the
        start. The Backend Repo's Step 0 works above it, fills the
        Record Stubs, and main moves to the branch's tip by
        fast-forward at Step 0's close, with no cleanup. So main moves
        only at a gate's close, and the start's commit, the first
        *settled snapshot*, stays on main unchanged (Change, in
        keeping knowledge,
        `knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md`
        §3.2, *Read Copy Changes*). Weighed against the start straight
        on main, which moves main at no gate. Not decided (2026-12-01,
        the agent).
      - where the Repo Register lives: Change, in keeping knowledge
        defines it, and no file holds it yet (§1 there). The birth
        writes the Backend Repo's row in it (§3.2 there). The first
        choice weighed: the same table, `ARCHITECTURE.md` §2.5, the
        Exploration Repo's row taking the *settled snapshot*. Another,
        the reviewer's: a column naming each row's kind, CBC Run,
        Exploration Repo or Backend Repo, in place of the note under
        the table (`4b35e3c4`). The kind changes at the birth, from
        Exploration Repo to Backend Repo, and the name stays.
      - how the birth meets a repo that already exists: the Pure Seed
        makes a new repo and its hygiene commit. An Exploration Repo's
        main starts at the Hygiene Base too (`8b21e240`), and holds the
        brief above it, where the Pure Seed's main holds nothing more.
        So the Pure Seed's step 3 is skipped.
      - the Pure Seed's prompt speaks of a Receipt Branch never merged,
        and says the problem arrives later; at this birth the brief is
        already on main.
      - the Pure Seed's step 2 strips footers under `.claude/shapes`,
        which no step has made by then: the Output Shapes land in step
        4. Under `bash -e` step 2 stops there; pasted by hand it runs
        through (devlog 2026-11-30, night; noticed again 2026-12-01,
        the Output Shapes Plan Step). Since the waiting files' Plan
        Step the container holds no `.claude/skills` or `.claude/rules`
        either (2026-12-02).
      - the Pure Seed's step 6 check says the second seed commit holds
        "the method and stack Agent Skills with the method's Output
        Shapes and their Glossary Names": the shapes-lifecycle Agent
        Rule, the retrospective pair and the visual-comparison Agent
        Skill are left out (2026-12-01, the visual-comparison Agent
        Skill's Plan Step), and the one-home and writing Agent Rules
        and the commit-plan and commit-messages Agent Skills, which
        left the first seed commit for the second (2026-12-01, their
        Plan Steps). Change's two Adapted Cases, the Defined Terms and
        `.claude/kit-version.md` have a check item of their own
        (2026-12-02, the waiting files' Plan Step).
      - a check that names a seed commit by its order is compared
        with the whole run's `git log`, not only its files: step 6
        named the second seed commit for the third from `76ada18c`,
        and that Plan Step's whole run passed (2026-12-02, the Kit
        Copy list's Plan Step, stage 5).
      Trigger: TODO's "Rewrite today's Maintainer Repo into the layers
      model, by the map" closed, the waiting files' item with it, and
      TODO's "Consider renaming five noun-named Agent Skills, and the
      Backend Kit's old words" closed: the birth delivers the Backend
      Kit as the layers model has it, its words decided (2026-12-01,
      the reviewer).
      See: devlog 2026-09-26, evening; and 2026-09-30, night,
      later, where `pure-seed.md` was brought up to date for it;
      devlog 2026-12-01, the close of "The first Exploration Repo,
      from project idea to birth", where stage 5 was re-cut.

- [ ] Consider renaming five noun-named Agent Skills, and the
      Backend Kit's old words (2026-11-29, the reviewer; widened
      2026-11-30).
      Context: a new Agent Skill is named by its act, a verb, and never
      shares a name with the idea it applies
      (`knowledge/backbone-ideas/agent-files.md` §7, *Agent Skills and
      Agent Rules*). Ours from before that rule are nouns:
      commit-messages, commit-plan and visual-comparison. Nothing has
      gone wrong with them. Each is also shipped, kept in
      `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/`,
      so a rename reaches the Backend Kit, and every pointer to it moves. The Backend Kit's
      cbc-framing and cbc-slice are nouns too, and each shares its
      words with a concept Name, CBC Framing and Invariant Slice, so a
      search for one finds both (2026-11-30, the cbc-framing Plan
      Step's opening: renamed here, not at its move). The old words go
      in the same pass: the Backend Kit's texts still say CBC Run, CBC
      Run Briefing, "CBC Run" on 73 lines in 24
      layer-3 files besides cbc-framing's, 58 of them in the stack's
      three, by `git grep` on 2026-11-30. Each is retired, renamed, or kept with an
      entry in the Backend Kit's terms text. A word is decided for the
      whole Backend Kit when a Plan Step first meets it, and applied
      in that Plan Step's files; this pass applies each decided word
      to the files not yet touched, and decides the words none has
      met. Nothing ships before the rewrite closes, so a half-changed
      Backend Kit never reaches a Backend Repo (2026-12-01, the
      reviewer). The same pass settles one form
      for the Backend Repo in every Backend Kit text: "this repo", on
      58 lines in 26 layer-3 files besides cbc-framing's, reads as the
      Maintainer Repo when read here; "this Backend Repo" reads right
      from both sides (2026-11-30, the reviewer). The same pass gives
      every Defined Term the Backend Kit's texts use an entry, a
      header line's too: by one search, Backend Repo, Backbone Idea,
      Problem Domain and Records Table have none, most in the
      understanding texts' headers (2026-11-30, the cbc-slice Plan
      Step's close); the glossaries Plan Step added the 6 that the
      delivered glossaries defined and the terms text lacked. Concept
      Repo, CBC Run Hand-off, Pure Seed and Work Approach lost their
      definition with those glossaries, and are decided in this pass.
      The establishment walk's section *The Names defined here*
      repeats 3 of the terms text's entries in bold, against its mark
      (2026-12-02, the glossaries Plan Step, decision 3). Approach on Trial and Approach on Trial Stage
      are retired, with Knowledge on Trial, and get no entry. The
      Backend Kit's 7 lines that still name Approach on Trial, by
      `git grep`, change in this pass: 2 in the playbook, 2 in the
      Entry File, and 1 each in the one-home, writing and
      commit-messages Instruction Texts (2026-12-02, the New knowledge
      Plan Step, decisions 3, 4 and 9).
      Decided so far, each for the whole Backend Kit:
      - cbc-framing becomes `frame-the-system`, and cbc-slice
        `build-the-next-slice`; commit-messages, commit-plan and
        visual-comparison keep their names (2026-11-30, the reviewer;
        `TODO-CONVERSATION-MEMORY.md` §37);
      - "CBC Run", where it means the reader's own repo, becomes
        "this Backend Repo"; it stays where it names a real past CBC
        Run, and the terms text's entry is narrowed to the repos born
        before 2026-11-29 (2026-11-30, the reviewer; §37);
      - "this project", and "this repo" where it means the reader's
        own repo, become "this Backend Repo" (2026-12-01, the
        reviewer; first met in the Output Shapes Plan Step);
      - "Concept Deliverer" becomes "Maintainer Repo" (2026-12-01,
        the reviewer; the same Plan Step);
      - "CBC Run Ask" and "CBC Run Reading" are retired with today's
        exchange (ADR-0091): what a Backend Repo hands back is a Copy
        Change, and the Maintainer Repo reads it back; its own new
        text stays in it (2026-12-01, the reviewer; the same Plan
        Step; narrowed 2026-12-02, the New knowledge Plan Step);
      - "Backend Repo" gets an entry in the terms text (2026-12-01,
        the reviewer; first written in the same Plan Step).
      - "Glossary Name" retires from the Backend Kit: a Backend Repo
        writes its own words as Defined Terms in its own terms text,
        `docs/defined-terms.md` (2026-12-02, the reviewer; the
        glossaries Plan Step, decisions 1 and 2).
      - "the next CBC Run" becomes "the next Backend Repo", and
        `RETRO.md`'s row status "next CBC Run only" becomes "next
        Backend Repo only" (2026-12-01, the reviewer; first met in the
        retrospective pair's Plan Step).
      Open: the compound Names, §37's decision 3b.
      Ideas:
      - the brief replaces the CBC Run Briefing as cbc-framing's input:
        an Exploration Repo hands framing its `BRIEF.md` (2026-11-30,
        the first Exploration Repo's Plan Step).
      - cbc-framing commits its input, unchanged, at
        `docs/system/framing/briefing.md`; with `BRIEF.md` already on
        main, that is a second copy. A frozen record, or a pointer to
        `BRIEF.md`: decided in the same pass, or when cbc-framing first
        runs in a born Exploration Repo (the same Plan Step).
      Trigger: due before the first Backend Repo's birth, which waits
      for it (2026-12-01, the reviewer); or the five CBC Agent Skills'
      restyle, if it comes first: the restyle changes the same lines.
      See: devlog 2026-11-29, the conventions manual's Plan Step;
      `TODO-CONVERSATION-MEMORY.md` §37, *The Backend Kit's old words*.

- [ ] Consider adding "Knowledge" to the Names of the layers' Ideas,
      and making "project idea" a Name (2026-11-30, the reviewer).
      Context: "Idea" in a Name means a knowledge text: Backbone Idea,
      205 uses in 65 files; Problem Domain Idea, 225 in 63, by
      `git grep` on 2026-11-30. The explore-project-idea Agent Skill
      brings "project idea", lowercase, for what someone wants to
      build, as the frame-the-system Agent Skill already says it. The two
      are told apart by case alone. Made a Name, "project idea" would
      be Project Idea, and case would no longer tell them apart.
      Ideas:
      - Backbone Knowledge Idea, Problem Domain Knowledge Idea; a Name
        built on them grows past writing rule 9's 4 words;
      - Project Idea, defined where explore-project-idea's
        understanding text defines its Defined Terms.
      Trigger: a reader, agent or human, takes a project idea for a
      knowledge Idea, or the reverse; or a text gives "project idea" a
      meaning plain English does not, which makes it a Name.
      See: devlog 2026-11-30, late night, the first Exploration Repo;
      `TODO-CONVERSATION-MEMORY.md` §38, *Knowledge in the Ideas' Names*.

- [ ] Decide whether the concept, the conventions and the
      ways of working keep examples (2026-10-21, the reviewer).
      Context: CBC Run 4 read CBC Run 3's real Enemy Collision Kills in the Output Shapes' examples
      at birth, and its CBC Framing copied them in places (ADR-0061).
      The method's worked example, 328 lines in both the frame-the-system
      and the build-the-next-slice Agent Skills, is an order service that weighs "Orders are
      never lost AND payment always completes"; the concept's
      chapters, the build-the-next-slice workflow, the playbook, `writing.md` and
      the stack's references hold smaller ones. CBC Run 5,
      `event-tickets`, was born with all of them.
      Ideas:
      - examples stripped to a description of what must be done.
      - examples kept, drawn from a domain no CBC Run will build.
      - examples kept where a reader learns, gone where a CBC Run acts.
      - a second worked example on another kind of problem, keeping
        this one: CBC Run 5 framed two Responsibility Areas and a
        LAYER-5 not empty (its CBC Run Reading of 2026-10-22, §4, *What run 5 teaches
        the worked example*).
      - the worked example shows that one claim may hold two halves:
        CBC Run 6 framed one claim for both halves of its briefing,
        which the example rejects as overloaded, and it held through
        seven slices (its CBC Run Reading of 2026-11-26, TAUGHT-4).
      Trigger: the frame-the-system Agent Skill is rewritten.
      See: devlog 2026-10-21, evening; `TODO-CONVERSATION-MEMORY.md`
      §10, *Examples in the concept, the conventions and the approaches*.

- [ ] Decide how work is run by agents: delegation, model and
      effort by kind of work, forks or fresh agents, new challenges
      and look-backs; and what the agent's setup holds, and where
      that is recorded (2026-10-22, the reviewer).
      Context: nothing here says when a lead agent hands work to
      others, with which model and effort, or whether a fork or a
      fresh agent takes it. On 2026-10-21 the agent sent 3 readers
      to CBC Run 4 and 8 to the close read on its own judgement; CBC Run 4
      changed model mid-run with no record of why. `/doctor`,
      2026-10-22: 69 general-purpose agents in 29 days, none given
      a model, so all on Opus: 11% of a week's usage. New challenges
      have the cover-new-work Agent Skill; looking back was tried in CBC Run 5. CBC Run 5 delegated nothing.
      Ideas:
      - low effort to read and collect; the highest to find the
        options; medium or high to implement and summarise.
      - a lead agent fans out readers and keeps the decisions.
      - each delegation leaves one line: the kind of work, the
        model, the effort, whether it paid.
      - written during the work first, by the cover-new-work Agent
        Skill; a convention of its own, or a section of agent files.
      - one default model for every subagent, offered by `/doctor`
        and held for this item.
      - before a new Agent Skill is proposed, search what exists: the
        plugin marketplace (`/plugin`, 315 plugins) and the account
        Agent Skills.
      - setup records stay in `.claude/decisions.md`, or user-wide
        switches (`~/.claude/settings.json`, every project) go
        elsewhere.
      - a table of what is on or off, each graded by its evidence
        (can't run here, no trigger, named trigger, regular work),
        what it does, where it applies; the first is in
        `.claude/decisions.md`, 2026-10-22, the account Agent Skills.
      - Agent Skills not ours (account, built-in, plugins) arrive and
        change without us: when the table is graded again, and by
        whom.
      - read and grade into the table the plugins nearest this
        work: `session-report`, `hookify`, `claude-code-setup`,
        `superpowers`, `mattpocock-skills`.
      - the `session-report` plugin, for what each delegation cost,
        only if `/usage` cannot answer it; not run, known from its
        catalog listing.
      - where a habit of working with the reviewer lives:
        `CLAUDE.local.md`, the agent's memory, or an Agent Rule. On
        2026-10-23, staging a TODO line at once went to
        `CLAUDE.local.md`; memory loads only when recalled.
      - a manual's "What this is made usable as" also names any
        `CLAUDE.md` line and the settings it leaves to the operator,
        so `CLAUDE.local.md` holds only those
        (`knowledge/backbone-ideas/agent-files.md` §10, *The operator's file*: settings,
        never rules).
      - or that section splits in two: the approaches, and what
        reaches the agent's setup.
      - `CLAUDE.local.md` repeats two rules, both commit messages':
        commit on the word, and a stop at each boundary
        (`knowledge/backbone-ideas/commit-messages.md` §5, *Commit on the word*). Yet agent files count how often the agent stops as a
        setting (`knowledge/backbone-ideas/agent-files.md` §10, *The operator's file*). Refinement Round
        2's FINDING-194 found it again.
      - "never rewrite main across 35edd3f" lives only in the
        agent's memory, unseen by any reader of the repo. Its
        failure is not noticing the moment, a rebase: a Local Rule
        for our `CLAUDE.md` (`knowledge/backbone-ideas/agent-files.md` §5, *How the Entry File is written*)?
      - what survives what, lived 2026-10-30: a model switch inside a
        session keeps the transcript; an agent the usage limit stopped
        keeps its transcript and resumes by `SendMessage`; a new
        session keeps the repo, the devlog's Resume line and the
        user's memory files only. How an agent works states the rule
        (`knowledge/backbone-ideas/how-an-agent-works.md` §5, *Write-back*);
        the Tool Binding (`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/claude-code-tool-binding/understanding.md`)
        would hold the mechanics.
      Trigger: the rewrite done.
      See: devlog 2026-10-21, evening; `TODO-CONVERSATION-MEMORY.md`
      §11, *How work is run by agents*; `.claude/decisions.md`, 2026-10-22, the account Agent Skills.

- [ ] Give auto-run its shape as our own Adapted Case, for preparing a
      full-auto CBC Run (2026-10-22, the Plan Step that birthed CBC Run 5;
      reworded 2026-12-02, the New knowledge Plan Step, decision 8).
      Context: drafted for CBC Run 5 and used twice, for CBC Runs 5
      and 6 (`.claude/approaches-on-trial/auto-run.md`, its use note;
      CBC Run 6's note written at its CBC Run Birth's close, `e5bb8ca`). Its
      open questions: what in the CBC Run Hand-off is general enough for
      the Container Group, and whether the light read of the last CBC
      Run cost anything. The judging of CBC Runs 4, 5 and 6 gathered its
      evidence: full auto held in all three; the reviewer's message
      mid-run; the run file against the delivered forms; CBC Run 5's
      nine lessons for the next CBC Run; decision logs nobody read.
      Trigger: the next full-auto CBC Run's hand-off is prepared.
      See: devlog 2026-10-22; `temp/reading-run-6-2026-11-26.md` §6,
      *The work*.

- [ ] Give idea-reread its shape as our own Adapted Case (2026-11-28,
      the retrospective manual's Plan Step; reworded 2026-12-02, the New
      knowledge Plan Step, decision 8).
      Context: drafted from the reread of the Problem Domain Ideas,
      it was used four times since, at the closes of the retrospective
      manual's, the writing manual's, the shapes manual's and the
      concept split's Plan Steps
      (`.claude/approaches-on-trial/idea-reread.md`, its Uses). Its
      first evaluation, on 2026-11-29, set the next at its tenth use.
      Its open points are its *Not known yet*.
      Trigger: its tenth use, counting the run it was drafted from.
      See: devlog 2026-11-28, the retrospective manual's Plan Step.

- [ ] Decide how texts are checked to stay true after the rewrite: a
      one-home sweep, a standing full read for missing Fact
      References, and a test of Fact References and foundations as a
      whole (2026-11-26, merged from three items of 2026-10-22,
      2026-10-27 and 2026-10-28, the reviewer).
      Context: each is a check that a text still holds after a change.
      The sweep looks back over finished work for a fact with two
      homes. The full read finds a line that relies on a fact elsewhere
      with no Fact Reference, which no grep finds; its trigger fired at
      the refinement's last read, the refinement's FINDING-1625 and
      1626. The test walks every scenario a change brings through the
      grep and the read. The rewrite reads every text and rewrites most
      Fact References, so a check of today's texts would check what
      goes. The three items' Ideas are in git, at `f83d146b:TODO.md`,
      lines 768, 1226 and 1256.
      Ideas:
      - the scripts behind a count kept, so a recount needs no rebuild:
        the inventory's of 2026-11-03 were not, and the map's were
        written again from its §7, then checked against the old numbers
        (2026-11-26, the map's close).
      - a grep for a moved fact's words, not only its old path: when
        the scratch space got its home in records' §15, repo hygiene's
        understanding text still retold its why, with no pointer the
        rename grep could find; the reviewer's question found it
        (2026-11-27, records' Plan Step). The same for a moved file:
        each text that says what a folder holds, in words, is re-read;
        the records' move left two such lines, found at the Entry
        File's move (2026-11-27, the agent-arrangement manual's Plan
        Step).
      - the Defined Terms check run at each layer text's commit, not
        only at the close: two new texts used a Defined Term they did
        not borrow, found by script at the close (2026-11-27, records'
        Plan Step). Writing rule 10's title length too: one title ran
        36 characters, found at the close (2026-11-27, the
        agent-arrangement manual's Plan Step).
      - a sweep for borrows searches every Borrow Table row in the
        repo, by the row's form, not the folders thought to hold them:
        the deliver-the-kit-update Agent Skill's table was missed, and
        found after its commit (2026-11-27, the agent-arrangement
        manual's Plan Step).
      - a script that replaces a word compares the heading text before
        and after, not only the count: a sed for "Claim" lowercased
        "## 10. Claims", and every pointer's title missed it; the
        count still matched (2026-11-27, the Agent Model's Plan Step).
      - a trigger names the idea it waits for, not a text: one named
        "How an agent works, in keeping knowledge, written", and fired
        when that text was written without the idea; the rename grep
        for a text being written looks for triggers naming it
        (2026-11-27, the Agent Model's Plan Step).
      - a part check at a Plan Step's opening lists each rule of the
        source, not each section: the body's line of 72 sat inside the
        commit-messages manual's §2.1, and was found unplaced only at
        the manual's deletion (2026-11-27, the commit-messages manual's
        Plan Step).
      - whether a text names what it stands on in a field a script
        reads, such as the Foundation Line, or in its header comment: a
        script reads a field, a person reads either, and the agent may
        be given neither (2026-11-29, the conventions manual's Plan
        Step, decision B).
      - a sweep of the texts a rule governs, when the rule changes: one
        home's re-reads cover what stands on a text and what points at
        it, never what a rule such as a writing rule governs (from
        "Make the conventions index a full Local Map", 2026-09-30,
        which left at the conventions manual's Plan Step).
      - whether a refinement is the second check on text kept true:
        the checks at each change are the first, a refinement the
        second, and a finding's cause the way back from the second to
        the first; the reviewer's view, 2026-10-31 (the refinement
        Approach on Trial, *Not known yet*, in git at `2a084713`;
        `.claude/understanding/refine-old-text.md` §6, *A finding and
        its rule*).
      Trigger: the rewrite done.
      See: `TODO-CONVERSATION-MEMORY.md` §14, *A sweep, and what
      looking back is*, §21, *A full read for missing fact
      references*, and §22, *Testing fact references and foundations
      as a whole*.

- [ ] Decide how an item names the items it waits on, and what
      happens when one closes (2026-10-24, the reviewer).
      Context: TODO sorts by section, Now, Next and Later, then by trigger; within a section,
      by when added. Some triggers name another item in free prose.
      One named an item that did not exist ("the item on what a
      thing is"), and two waited on the text-division item, with
      nothing to find them when it closed on 2026-10-24. Order
      mattered twice in that item's own work. That day Now held 1
      item, Next 24, Later 33.
      Ideas:
      - a trigger names each item it waits on by quoting its first
        words, a Fact Reference; several are allowed.
      - at an item's close, grep TODO for its first words; an item
        whose waits are all closed moves up in the same commit.
      - at a Plan Step's close triage, Next is ordered: ready items first,
        and among them those others wait on; a cycle is split,
        merged or decided provisionally.
      - no re-sort when an item is added.
      Trigger: the next Plan Step's close, at its triage.
      See: devlog 2026-10-24, the text-division item.

- [ ] Decide whether a session's end has a home of its own, and
      what it holds (2026-10-22, the reviewer).
      Context: a session's end is spread out.
      Records ask for a devlog entry and a Resume line
      (`knowledge/backbone-ideas/records.md` §6, *The devlog*). Two habits
      live only in the agent's own memory: a line per
      delegation, and, from 2026-10-22, one missing-context
      finding. A reader of the repo sees neither.
      Ideas:
      - a convention of its own, by its moment; the sweep its
        twin for work that has landed.
      - a section of records' devlog part
        (`knowledge/backbone-ideas/records.md` §6, *The devlog*), since most of it is devlog writes.
      - written during the work first, by the cover-new-work Agent
        Skill (ADR-0092).
      - an Agent Rule loaded every session, naming each duty and its
        home.
      - its twin, a session's start: what is read first.
      - a session's end runs the sweep first, then writes its
        devlog entry. Weigh against the missing-context findings,
        which a sweep was to decide in a batch.
      - when the devlog entry closes a piece of work, look back at
        what the new thing touches. Tried once by hand, 2026-10-28:
        all 67 TODO items read against ADR-0070 and ADR-0071, 17
        touched, two of them real gaps (`e219401`, `8d5212d`), the
        rest reminders; too heavy to run after every decision, and
        dropped. The moment is worth a Plan Step Gate item; lighter forms to weigh:
        only the items in the decision's area, a fresh agent, or only
        at a big piece of work's close.
      - a check of the chat, on trial in `CLAUDE.local.md` since
        2026-11-07: each correction or rule said only in the chat is
        placed or let go, and the agent's memory notes written or
        changed are shown to the reviewer. Three such rules were found
        at that session's end that lived nowhere else.
      - the agent's memory is not in git, so its changes leave no
        history, and how an agent works says the repo is the only
        durable memory (`knowledge/backbone-ideas/how-an-agent-works.md` §2, *The agent's parts*, §5, *Write-back*): add both to
        the problem draft (§3.1, and §2.2 as a gap seen); check
        what `/memory` covers; at each check, ask per note
        whether it stays, moves into the repo, or goes.
      Trigger: with "Decide how texts are checked to stay true after
               the rewrite", its twin; ADR-0063's kinds of text now
               say where either belongs.
      See: devlog 2026-10-22, later; `TODO-CONVERSATION-MEMORY.md`
      §12, *A session's end*.

- [ ] Decide how commits cited by hash can still be regrouped
      (2026-10-19, the reviewer).
      Context: our `commit-plan` Agent Skill regroups a Commit Set's commits before
      its close (`knowledge/backbone-ideas/commit-sets.md` §6, *The close*), and a regroup gives them new hashes. This repo cites
      hashes in Living Text: the refinement's file, TODO, other
      commit bodies. So the refinement's commits up to `ccce6af`
      were not regrouped, and the history keeps every small fix,
      each reviewed as it landed.
      Ideas:
      - cite records, not commits: Living Text points at a devlog
        entry or a section; hashes only in history.
      - cite at the close: while a Commit Set is open nothing durable
        cites its hashes; the close cites the final ones.
      - rewrite the citations with the regroup: a map of old hash
        to new, grepped and replaced in the same rewrite.
      - regroup only on the branch, before main takes it.
      Trigger: a Commit Set wants a regroup, and its hashes are cited.
      See: devlog 2026-10-19, regrouping.

- [ ] Try a readability pass, the reviewer marking where text is
      hard to read (2026-10-18, the reviewer).
      Context: a refinement's finding names a broken rule, so text
      that meets the rules stays, even when it could read better
      (`.claude/understanding/refine-old-text.md` §6, *A finding and its rule*). Polish
      with no rule has no end: a reader asked to look always finds
      something. The reviewer is the reader the text fails, and asks
      "explain simpler" after most answers with parts.
      Ideas:
      - each mark is a finding; a file is done when the reviewer
        reads it without a stumble.
      - a pattern in the marks becomes a rule in
        `.claude/rules/writing.md`, so a refinement's Writing Finding Kind
        catches it after.
      - what is read most first: the README, our Agent Skills and
        Agent Rules, what ships.
      - the agent polishing alone, only where a rewrite cuts words;
        the reviewer checks each one for drift in meaning.
      Trigger: the first rewritten texts land.
      See: devlog 2026-10-18, readability.

- [ ] Read text for its level in the chain, the Levels Finding Kind,
      both ways across each boundary (2026-10-31, the reviewer).
      Context: each kind of text has its own job. An Understanding Text
      says what is known, and why; an Instruction Text built on it
      applies it, and does not explain it (`knowledge/backbone-ideas/one-home.md`
      §7, *What stands on a text*). A Backbone Idea names no Problem
      Domain, and a Problem Domain Idea no Adapted Case (`knowledge/backbone-ideas/change.md`
      §4, *The arrows*, its **Rules**). Text at the wrong level breaks
      that. Found at commit 5 of ADR-0078's Commit Plan: the facts-in-sync
      manual's §3.4 first listed its six rules with almost no why.
      Ideas:
      - the four cells: a Backbone Idea holding one Problem Domain's
        details; a Problem Domain Idea retelling its Backbone Idea; an
        Understanding Text stating rules with no why; an Instruction
        Text explaining why.
      - per passage: which level it belongs to, and whether the level
        it belongs to already holds it.
      - a passage of why in an Instruction Text moves to its
        Understanding Text, or goes.
      - a Finding Kind of the next refinement, if one comes again
        (`.claude/understanding/refine-old-text.md` §11, *Open
        questions*, question 2); ADR-0078 is the new rule that makes it
        due.
      Trigger: a refinement of the rewritten repo is planned.
      See: ADR-0078; `TODO-CONVERSATION-MEMORY.md` §28, *Text at the
      wrong level of the chain*.

- [ ] Run this repo's retrospective, on trial (2026-10-17, from the
      Plan Step Gate of PLAN's Step 10).
      Context: this repo has no project end. Its Plan Steps close on
      "lessons written back where they came from", which names the
      places but no method. On trial, it runs both of the Backend
      Kit's Agent Skills for looking back on itself, from
      `delivery/container/`, in place of that close item: its parts
      are the concept, its ideas, the delivery and its records, and
      its next Plan Step plays a next Backend Repo's part. The verdict
      says whether it holds its own copies of them.
      Trigger: the rewrite done.
      See: ADR-0057, decision 4; the retrospective manual, The seats,
      in git at d53123af.

- [ ] Judge the Conversation Memory trial (2026-11-01, the
      refinement's last read).
      Context: this repo put `TODO-CONVERSATION-MEMORY.md` on
      trial (`.claude/understanding/conversation-memory.md` §3,
      *The trial*). The trial runs on as it is, three
      forms included, and is judged later, on the reviewer's word.
      If it holds, it reaches CBC Runs through the Container Group;
      if not, it goes.
      Trigger: the rewrite of today's repo into the layers model
      (ADR-0082) reaches the records.
      See: devlog 2026-11-01, the last read's work.

- [ ] Read the frozen CLAUDE template's stance bullets against a
      full CBC Run's derived Entry File (2026-09-06, the reviewer).
      Context: the template's method half, from the method's first
      walk, is frozen at `docs/baselines/claude-md-template-v1.md`.
      No CBC Run Birth can judge the stance bullets, the template's lines on
      how to work: only a CBC Run that has framed and built. Three
      texts to compare: the CBC Run's `CLAUDE.md`, frozen v1, and
      `cbc-derived-claude-walk1.md`; a Record Harvest re-enters the template
      only from that CBC Run Reading, each line traced to the CBC Run. CBC Run 3
      has had no Release; CBC Run 4 released the same project, so its
      Entry File is read, CBC Run 3's beside it.
      Trigger: the concept's rewrite reaches the Backend Kit's Entry
      File, whose body keeps today's words until then.
      See: devlog 2026-09-06 (the template re-cut).

- [ ] Decide whether a single commit's subject is counted by script
      when it is written (2026-11-19, the reviewer).
      Context: the writer aims at 50 characters, and the checks, at a
      Plan Step's close and a session's end, pass a subject up to 70
      (ADR-0083). Nothing counts a single commit's subject when it is
      written; a Commit Plan still counts its own. Each subject past
      70 a check finds counts here, fixed or kept. Found so far: 0.
      Ideas:
      - found fast: the commit-messages Agent Skill counts each
        subject when it is written;
      - not sure yet: 5 more finds before deciding;
      - rare, and a reword cheaper than counting: drop the question.
      Trigger: the 5th subject past 70 found by a check.
      See: ADR-0083; devlog 2026-11-19, the subject's aim and its line.

- [ ] Decide whether every Adapted Case has an Adapted Understanding
      Text (2026-11-27, the reviewer).
      Context: the layers document defines an Adapted Case as its
      Adapted Understanding Text with the Instruction Texts built on it
      (`knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its
      Defined Terms*). Yet 10 of the Backend Kit's 15 Adapted Cases
      hold none: the six Record Stubs, the Decisions Log's Record
      Stub, the scratch space's README, the Entry File and the Defined
      Terms. The map's QUESTION-1 decided that a
      record with no why of its own has none, and a Backend Kit text
      holds only its own Adapted Case's whys (ADR-0087, decision 10).
      Ideas:
      - the definition gains the exception: a text only where the
        Adapted Case has a why of its own; else its header points at
        its Problem Domain Idea, as the Entry File's does (the
        reviewer's lean, 2026-11-27);
      - every Adapted Case gets a text, a near-empty one where its why
        is all at layer 2.
      Trigger: the layers document is next changed.
      See: devlog 2026-11-27, the commit-messages manual's Plan Step;
      `temp/rewrite-map.md` §10, *Shared questions*, QUESTION-1;
      ADR-0087.

- [ ] Rerun a finished Plan Step on full auto, from its decisions
      alone, and compare the two results (2026-11-28, the reviewer).
      Context: the agent stops at every commit for the reviewer's word
      (`knowledge/backbone-ideas/commit-messages.md` §5, *Commit on
      the word*). The stops stay: at them the reviewer finds what they
      want, often only once some work is done. The doubt is whether
      the stops also keep the agent from better solutions. A rerun
      would answer it with evidence, not a guess.
      Ideas:
      - a fresh agent gets only the Plan Step's decisions, as needs:
        what and why, no implementation choices. It redoes the work on
        a branch with no stops, and the two results are compared;
      - today a Plan Step's decisions mix needs with implementation
        choices; writing them apart is part of the rerun.
      Trigger: the first time the reviewer wants it, most likely in a
      Backend Repo's work.
      See: devlog 2026-11-28, the commit-plan manual's opening.

- [ ] Give the plan, the record of Plan Steps, a name that carries
      its subject (2026-11-28, the reviewer).
      Context: records names the plan by its kind alone, "the plan"
      (`knowledge/backbone-ideas/records.md` §3, *The records*). Since
      commit sets defined the Commit Plan, two plans exist, and "the
      plan" alone does not say plan of what. Until this is done, "the
      plan" names the record, and the Commit Plan is always written
      whole.
      Ideas:
      - "Work Plan", the reviewer's first thought, not yet sure;
      - the Plan Step and the Plan Step Gate are named from the plan,
        and may follow the new name.
      Trigger: the rewrite done, so each text is renamed once.
      See: devlog 2026-11-28, the commit-plan manual's Plan Step.

- [ ] Decide whether the layers document lists this repo's own
      Adapted Cases in a table, as it lists the Backbone Ideas and the
      Problem Domain Ideas (2026-11-28, the reviewer).
      Context: the question is the layers document's in keeping
      knowledge (`knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md`
      §5, *Open questions*). Its trigger, the second of this repo's
      own Adapted Cases, has passed: `.claude/understanding/` holds
      14 texts. The rewrite adds more, so the answer is weighed once
      it is done.
      Trigger: the rewrite's close, TODO's "Rewrite today's
      Maintainer Repo into the layers model, by the map".
      See: devlog 2026-11-28, the Problem Domain Ideas' reread, G1.

- [ ] Decide whether looking back and refinement each get a
      Backbone Idea (2026-11-29, the reviewer).
      Context: an idea that can be said without a Problem Domain's
      details is a Backbone Idea, even when one Problem Domain alone
      adapts it (`knowledge/backbone-ideas/layers-of-knowledge.md`
      §1, *Its Defined Terms*, and §3.1, *The Backbone Idea layer*).
      Taken at the shapes manual's Plan Step's opening, in place of
      the map's test, both Problem Domains working by it today
      (`temp/rewrite-map.md` §10, QUESTION-7). Looking back, in CBC
      backend design, and refinement, planned for keeping knowledge,
      were placed by the map's test. Refinement's half is answered:
      no Backbone Idea, and no Problem Domain Idea, until a lesson
      raises one (ADR-0094). Looking back's half stays open.
      Trigger: for looking back, its next change.
      See: devlog 2026-11-29, the shapes manual's Plan Step.

## Later / someday

- [ ] Release concept v2 (2026-10-17, from PLAN's Step N).
      Context: so a stranger, or future-you, can read, cite and copy
      from this repo without the archive. Four items of its own:
      - a CHANGELOG entry for the release;
      - README true for a stranger, who meets the method's words in the chapters (the Backend Kit's terms text, `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md`, defines them);
      - `docs/models/` checked against the repo, since `CLAUDE.md`
        sends a stranger there;
      - known issues filed here.
      PLAN held it until ADR-0057.
      Trigger: the rewrite done, on the reviewer's word.
      See: ADR-0057, decision 4.

- [ ] Decide what our CHANGELOG tracks, and how the Record Stub asks it
      (2026-10-21, the reviewer).
      Context: ADR-0003 (2026-08) made it the concept's log, for
      CBC Runs pinning a version; ADR-0039 decision 9 kept conventions
      out. Since v1 (2026-08-28), about 1,800 commits on main, counted
      2026-11-02, added the
      conventions, the Container Group, the Idea Models and Approaches on
      Trial, and none is logged. A CBC Run pins a commit and cannot read
      our changelog: its readers are us and a stranger after a
      release. `README.md`, `CLAUDE.md`'s records table and the
      changelog's header comment still name the pinners.
      Ideas:
      - track by exclusion: all but the records, our agent setup and
        `temp/`, so a new kind of thing is tracked from its first
        commit.
      - the concept version stays, for citation; the repo gets a
        release number of its own, each naming the concept version
        it holds (amends ADR-0003 and ADR-0039 decision 9).
      - one baseline entry at v2: what each group holds now, pointing
        at the ADRs, not rebuilt from commits.
      - a check at each Plan Step's close: every change outside the
        excluded paths has an entry, or is marked editorial.
      - what is tracked is read again when the repo grows a new kind
        of thing.
      - the Record Stub gains a `Tracks:` line beside `Versioning:`, decided
        at the CBC Framing Plan Step, with when to revisit it; the lesson goes in records' changelog part
        (`knowledge/backbone-ideas/records.md` §8, *The changelog*).
      - a Delivery Fill sets a CBC Run's two lines at birth, as the playbook
        fills its plan; we fill ours in place
        (`knowledge/problem-domain-ideas/cbc-backend-design/records-in-cbc-backend-design.md` §4, *The playbook*, moment 1).
      Trigger: the release item above opens; its CHANGELOG entry
               needs the answer.
      See: devlog 2026-10-21; `TODO-CONVERSATION-MEMORY.md` §4, *What our changelog tracks*.

- [ ] Decide how the worked example's two copies are kept: checked
      by a diff, or made one (2026-09-17, and 2026-10-15 for the
      check).
      Context: one document, byte-identical in the frame-the-system Agent Skill's and
      the build-the-next-slice Agent Skill's `references/`; the frame-the-system Agent
      Skill's is the owner. `.claude/rules/one-home.md` rule 5
      asks a check where two copies cannot be avoided (ADR-0053);
      today they are compared by hand at each edit, and were
      identical on 2026-10-15. Made one, the build-the-next-slice Agent Skill could not be
      installed without the frame-the-system Agent Skill.
      Ideas:
      - a diff of the two in the deliver-the-kit-update Agent Skill's
        gates, since a Kit Update is when the copies leave.
      - one document, once one Agent Skill is wanted without the other.
      Trigger: the two found different, the worked example's next
               edit, or a reason to install one Agent Skill without the
               other.
      See: devlog 2026-09-17, later.

- [ ] Decide whether the Infrastructure Contract carries a paragraph
      on the store's facility (2026-09-17, CBC Run 3).
      Context: CBC Run 3 wrote one at Step 3 — the ways its store makes
      two writers disagree — because the Agent Skill is silent on it. We
      held it rather than declined: one instance is not an Output Shape.
      CBC Run 3 says SL-2 did not lean on it; SL-2 faces no race.
      CBC Run 4 rebuilt CBC Run 3's problem from CBC Run 3's copies, so it
      cannot be the second CBC Run. CBC Run 5's CBC Run Reading of
      2026-10-22 has nothing on it.
      Trigger: a Backend Repo's work shows it writing one unprompted.
      See: devlog 2026-09-17, later still.

- [ ] Move the Agent Skills' `foundation` to concept v2 at the release
      (2026-10-08, ADR-0048).
      Context: the Method Group's Agent Skills say `foundation: concept v1`.
      ADR-0048 makes the next release v2, and the build-the-next-slice and
      frame-the-system Agent Skills already state its ranking.
      Trigger: the release that names v2.

- [ ] Decide whether an Agent Rule can be delivered on trial, as an Output Shape
      can (2026-10-08, CBC Run 3).
      Context: an Output Shape reaches a CBC Run but binds nothing until a
      Plan Step Gate reads it (ADR-0052); an Agent Rule learned in one CBC Run is in
      force in the next from its first Plan Step. CBC Run 3 asked after
      offering its Evidence Test Shape as an Agent Rule. Held: the question
      is real only once there is an Agent Rule we would deliver that way.
      CBC Run 3's RETRO D4 says a trial names the close that judges it,
      and the Plan Step Form says so since `0cdc50c`.
      Ideas:
      - ship it as a way of working on trial: in force only when a
        Plan Step takes it as its Work Approach, and each use comes back
        as a note (ADR-0058; trials retired by ADR-0092).
      Trigger: an Agent Rule we would ship that one CBC Run alone has lived.
      See: devlog 2026-10-08.

- [ ] Number the concept chapters' sections (2026-09-30).
      Context: their `##` headings are unnumbered, and nothing points
      into a chapter's section today. The chapters are the canonical
      text every CBC Run holds a copy of, so numbering them would change
      every copy for no reader yet
      (`knowledge/problem-domain-ideas/keeping-knowledge/one-home-in-keeping-knowledge.md` §3, *Numbering a section's parts*).
      Trigger: the first Fact Reference that needs a section of a
               chapter.
      See: devlog 2026-09-30, numbered parts.

- [ ] Does the playbook need a convention of its own? (2026-09-29,
      the reviewer)
      Context: records, in CBC backend design, describes it
      (`knowledge/problem-domain-ideas/cbc-backend-design/records-in-cbc-backend-design.md` §4, *The playbook*), and one playbook exists, the CBC Run's. It is not an Output Shape: an Output Shape is form, never content
      (`knowledge/backbone-ideas/output-shapes.md` §2, *What an Output Shape says*, and §4, *What an
      Output Shape is not*), and a filled-in template is not one; a
      playbook is content, copied and filled at birth.
      Ideas: a convention of its own, split from records' playbook part
        (`knowledge/problem-domain-ideas/cbc-backend-design/records-in-cbc-backend-design.md` §4, *The playbook*).
      Trigger: a second typed playbook.
      See: devlog 2026-09-29, the PLAN pass.

- [ ] Filter a maintainer's Container Group out of this repo, when one is
      needed (2026-09-29, the reviewer).
      Context: the Backend Kit's Adapted Cases for keeping knowledge,
      `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/`,
      are a Backend Repo's derivation of the conventions, and this
      repo's own files are the Concept Deliverer's
      (ADR-0042). No second maintainer repo exists, so no
      maintainer's Container Group does either.
      Ideas: filter this repo — keep the functionality and layout,
             drop this concept's own content.
      Trigger: a second maintainer repo.
      See: devlog 2026-09-29, the split.

- [ ] Move the Tiers Model to the Concept Garden (2026-09-30).
      Context: it maps the workspace, and the workspace has no home:
      the Concept Garden stays a plain folder until a second Concept Repo
      exists (`docs/models/tiers.md` §2.2, *Concept Repos*). Until then it lives here,
      beside the Idea-to-Output Model; `docs/models/` stays.
      Trigger: a second Concept Repo.
      See: devlog 2026-09-30, the Tiers Model.

- [ ] Name the discipline "lived is evidence, not text to copy"
      (2026-09-04, the reviewer).
      Context: the records table says what goes in a README, the
      Entry File and the internal records, and it slipped twice in
      one session the same way. Text a Newborn CBC Run had lived was
      taken because of where it came from, without checking it
      against the target record's rule.
      Trigger: a third slip — then the rule gets its guard.
      See: devlog 2026-09-04.

- [ ] Decide whether the cbc-bootstrap Agent Skill points at the Spring
      Stack Overlay, or "grow, never overwrite" stands (2026-09-18).
      Context: the `.part` files under
      `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/repo-hygiene/java-spring/` are pointed at by
      nothing, and six CBC Runs derived `.gitignore` by hand, the last CBC Runs 4, 5 and 6. They
      belong to the Stack Group (ADR-0029 decision 7) and move with the
      answer. Until then they break ADR-0029 decision 5, that what is
      about a group sits beside it, an exception the ADR records. The Change Walk named the wider
      gap: nothing ships a Stack Overlay, and a blind CBC Run cannot
      fetch one.
      Ideas:
      - Refinement Round 2's FINDING-203: the cbc-bootstrap Agent Skill and its
        walkthrough both tell a CBC Run to add a Stack Overlay below
        each hygiene file's marker, and no file ships one. The
        Agent Skill could point at the walkthrough's step 2 instead.
      Trigger: the cbc-bootstrap Agent Skill's hygiene step is rewritten.
      See: devlog 2026-09-18; `temp/reading-run-6-2026-11-26.md` §6,
      *The work*.

- [ ] Weigh three candidate rules for what makes an Update Note land
      (2026-09-17, the reply of the handbook).
      Context: the only outside reading of a note like it, one of our
      Delivery Notes of the day. The three candidates:
      - an opening ordered by weight let them plan their commit split
        from four lines;
      - "we are not asking you to write the convention" removed a
        pressure we did not have to name;
      - all four additions were usable with no follow-up question. None
      of the three is in Change, in keeping knowledge
      (`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md`
      §3.5, *Deliver the Kit Update*).
      Trigger: the first Update Note, before it is written.

- [ ] Add a level for System Guarantees held by absence to the enforcement
      hierarchy (2026-09-14, CBC Run 3's SL-1).
      Context: no process clock, no state outside the store — nothing
      to observe at runtime; its Structural Wall is a rule on the compiled
      classes. CBC Run 3 asks for a level between "single checked entry
      path" and "code review". It met it again in SL-2 and SL-4, and
      CBC Run 4 rebuilt the same problem from CBC Run 3's copies, so neither
      is a second CBC Run, and CBC Run 5's CBC Run Reading of 2026-10-22 has nothing on it. The hierarchy lives in
      `concept/02-guarantees-and-walls.md` and both of the build-the-next-slice Agent Skill's files: a
      concept change, with an ADR and the version question (ADR-0003).
      Trigger: a Backend Repo's work shows another System Guarantee
               held by absence.
      See: devlog 2026-09-15; and 2026-10-10.

- [ ] Decide whether the worked example shows an Invariant Slice that
      inherits its Structural Wall (2026-10-10, the CBC Run Reading of CBC Run 3).
      Context: CBC Run 3's SL-4 built no Structural Wall — SL-3's one statement
      already held its invariant — and owed proof only, against its
      own instance killed mid-write and an outcome its caller cannot
      know. The worked example has no such Invariant Slice and no such
      adversity. One CBC Run's Invariant Slice, so held.
      Trigger: a second CBC Run whose Invariant Slice inherits its Structural Wall.
      See: devlog 2026-10-10.

- [ ] Decide whether the build-the-next-slice Agent Skill says a Red Run removes the Structural Wall Backstop too
      (2026-10-10, the CBC Run Reading of CBC Run 3).
      Context: the Agent Skill says a Structural Wall that already stands is removed on
      the working tree for its Red Run. SL-4's Red Run as signed stayed green:
      the store's check on the units held caught both orders, and the
      evidence went red only with the one transaction and that check
      both gone. CBC Run 3 revised its plan for it and proposed no edit.
      Since `2674c03` the Agent Skill asks the Red Run to note whether each
      Structural Wall Backstop was seen or is unproven; removing it is not asked.
      Trigger: a second Invariant Slice whose Red Run a Structural Wall Backstop holds green.
      See: devlog 2026-10-10.

- [ ] Decide whether a second service family earns its own
      walkthrough (2026-08-28).
      Context: beside `postgres-setup-walkthrough.md`; the test is
      long, sequenced, likely to recur.
      Trigger: a CBC Run first standing up a non-PostgreSQL service.

- [ ] Revisit "backend" in the Agent Skills' description lines
      (2026-09-06).
      Context: kept — it names the real scope of the Agent Skills, and
      every CBC Run so far is one. The Stack Group's Agent Skills' bodies
      (compose, Flyway, Spring Boot) are backend-born too.
      Ideas: start with the description lines.
      Trigger: the first non-backend CBC Run.
      See: devlog 2026-09-07.

- [ ] Tune the Stack Group's Agent Skills' trigger descriptions (2026-08-28).
      Context: unoptimized since import (archive STATUS).
      Trigger: an Agent Skill under- or over-firing in a CBC Run.

- [ ] Harvest how public docs beyond the README live, when a CBC Run
      lives it (2026-08-30).
      Context: public docs beyond the README, written once there is
      something to say, saying only what is already true, and
      refreshed at each Invariant Slice Close. Seen in the
      safe-reservations repo, never lived by a CBC Run of ours.
      Trigger: a CBC Run first writing public docs beyond its README.
      See: devlog 2026-08-30 (doc projection checked).

- [ ] Decide whether our own Agent Skills and Agent Rules keep their
      line pointing at their understanding text (2026-12-02, the
      reviewer).
      Context: 11 of them point at their understanding text, by
      `git grep` on 2026-12-02: in their body, such as "Why each
      stage is so: `.claude/understanding/read-copy-changes.md`", or
      in a top comment. The Backend Kit's 15 Instruction Texts lost
      theirs: a pointer is read at every load and needed only at a
      change, and change-a-kit-copy, which loads at that moment, says
      where the Adapted Understanding Text sits by its name. Here no
      rule loads when one of our own Adapted Cases changes, so the
      naming would need another loaded text to say it.
      Trigger: the next Plan Step that changes how our own Agent
      Skills or Agent Rules open.
      See: devlog 2026-12-02, the Kit Copy list's Plan Step, its
      decision 8.

## Known issues (deferred deliberately — each entry: what, why accepted, when to revisit)

- The postgres image tag floats (2026-08-28). The infra-establish Agent
  Skill's Agent Skill Template `templates/compose.yaml` and the Adversity Harness reference both say `postgres:17`, so they can
  pull different minors at different times. Accepted: the shared
  major is a deliberate coupling, and no CBC Run has hit drift.
  Revisit: a CBC Run's first minor-drift surprise — then pin both
  tighter, to a full version or a digest.
