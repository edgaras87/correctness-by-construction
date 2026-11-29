# Output Shapes, reread

<!-- A draft: the findings of the idea-reread Approach on Trial, run at
     the close of the open Plan Step "Rewrite the shapes manual into
     the layers" (PLAN.md), before their fixes. Each finding names its
     file, section, quote, the question it answers, the agent's
     recommendation and, once the reviewer decides, its ending.
     Deleted at the Plan Step's close; git keeps every version. -->

## 1. Output Shapes

Read whole: the Backbone Idea, `knowledge/backbone-ideas/output-shapes.md`, then its one Problem Domain Idea beside it, `knowledge/problem-domain-ideas/cbc-backend-design/output-shapes-in-cbc-backend-design.md`. The four questions were asked of the Backbone Idea too, its first such run (`.claude/approaches-on-trial/idea-reread.md`, *Not known yet*).

Question 1 finds nothing: no section of either reads as an account; the lived cases sit only in the headers. Question 2, asked of the Backbone Idea as "does it hold anything only one Problem Domain holds?", finds nothing: its body uses only layer-1 Defined Terms and gives no example. The layers Backbone Idea's rule "Only what is true for every Problem Domain goes up to layer 1" was checked against it: keeping knowledge does not use Output Shapes, and nothing in the Backbone Idea is false there.

**S1.** Backbone Idea, §2, *What an Output Shape says*.
- Quote: "An Output Shape that restates it is a copy, and a copy drifts."
- Question 3: that a copy with no Fact Reference to its owner is a second home, and drifts, is one home's (`knowledge/backbone-ideas/one-home.md` §3, *A fact and its home*). The line retells it with no Fact Reference.
- Recommendation: the sentence stays, with a Fact Reference to one home §3.
- Ending: taken as recommended (2026-11-29, the reviewer).

**S2.** Backbone Idea, the header's first sources, for §7.
- Quote: §7, "An Output Shape opens with one line that names the output it governs: which parts, of which kind of output."
- Question 4: the shapes manual never said it. It came from the shapes-lifecycle Agent Rule's opening, "A Plan Step finds the Output Shapes that apply to its work by that line", which the header does not name.
- Recommendation: the header's first sources add the Backend Kit's shapes-lifecycle Agent Rule, `delivery/container/.claude/rules/shapes-lifecycle.md`, its opening, the Governs line.
- Ending: taken as recommended (2026-11-29, the reviewer).

**S3.** Problem Domain Idea, the header, the reason for §4.
- Quote: "an Output Shape the Backend Kit held was written from CBC Run 3's records … (the shapes manual, §4.2; ADR-0052)."
- Question 4: §4.2 holds the reason, the next Backend Repo may build the same problem. That the Backend Kit's Output Shapes were written from a Backend Repo's records is the manual's *What this is made usable as*, its second item, which the citation does not name.
- Recommendation: the citation reads "(the shapes manual, What this is made usable as, its second item, and §4.2; ADR-0052)".
- Ending: taken as recommended (2026-11-29, the reviewer).

**S4.** Problem Domain Idea, §2, *Where a Backend Repo keeps them*, its rule.
- Quote: "A Backend Repo's Output Shapes, the Backend Kit's and its own, sit in one folder."
- Question 3: that a Backend Repo's Output Shapes sit in one folder, which nothing loads, is agent files' rule, in CBC backend design (`knowledge/problem-domain-ideas/cbc-backend-design/agent-files-in-cbc-backend-design.md` §5, *Output Shapes*). The rule restates it. What §2 adds is that both kinds share the folder.
- Recommendation: the rule reads "The Backend Kit's Output Shapes and the Backend Repo's own share that one folder."
- Ending: taken as recommended (2026-11-29, the reviewer).

**S5.** Problem Domain Idea, §3, *Output Shapes from the Backend Kit*, its third paragraph and third rule.
- Quote: "When an Output Shape comes to name a part only the work can produce, the Instruction Text that runs the work asks for it, or changes too."
- Question 2: that an Instruction Text asks for a part only the work can produce holds in every Problem Domain (`knowledge/backbone-ideas/output-shapes.md` §5, *Read only after the work*). The paragraph retells it with no Fact Reference. What CBC backend design adds is that both texts are Backend Kit Copies, so the Instruction Text's change is a Backend Kit Copy Change too.
- Recommendation: the paragraph points at the Backbone Idea's §5 for the rule, and keeps its example and the Copy Change. The third rule goes; the second reads "A change to a Backend Kit Copy of an Output Shape, or of the Instruction Text that must ask for a part it names, is a Backend Kit Copy Change."
- Ending: taken as recommended, the paragraph worded as shown to the reviewer: "When an Output Shape comes to name a part only the work can produce, the Instruction Text that runs the work must ask for it (Fact Reference to the Backbone Idea's §5). A check seen failing at the moment it should is such a part: it can only be known by looking at that moment. In a Backend Repo both are Backend Kit Copies, so when the Instruction Text does not ask, its change is a Backend Kit Copy Change too." (2026-11-29, the reviewer).

**S6.** Problem Domain Idea, §5, *A Backend Repo's own Output Shapes*.
- Quote: "the Maintainer Repo takes its skeleton and leaves its illustrations", and the rule "The Maintainer Repo takes its skeleton, never its illustrations."
- Question 2: that a reader in another repo takes the skeleton and leaves the illustrations holds in every Problem Domain (`knowledge/backbone-ideas/output-shapes.md` §6, *Its two layers*). The line and its rule retell it with no Fact Reference. That a Backend Repo's own Output Shape is handed over at its close is Change's (`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md` §3.7, *The cases*), and the section points only at Change's open question.
- Recommendation: the sentence on the skeleton points at the Backbone Idea's §6; the second rule goes; the handing over adds a Fact Reference to Change §3.7.
- Ending: taken as recommended (2026-11-29, the reviewer).

**S7.** Problem Domain Idea, §6, *Trial evidence*.
- Quote: "Which of what it keeps is trial evidence, and which could be an Output Shape, is not yet sorted."
- Question 4: the line states an open limit, and names no place that holds the sort. It is the map's row "Sort `docs/baselines/` by kind" (`temp/rewrite-map.md` §8, *Items from TODO*).
- Recommendation: the line adds that pointer. That the Maintainer Repo keeps trial evidence is keeping knowledge's work; the section stands here, since its rule is what a Backend Repo is never shown.
- Ending: taken as recommended, §6 staying here (2026-11-29, the reviewer).
