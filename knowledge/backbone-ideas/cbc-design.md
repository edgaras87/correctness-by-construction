# CBC design

<!--
What it is: a Backbone Idea, bound to no Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.1, The Backbone Idea layer).
Its place in the repo: knowledge/backbone-ideas/ (ADR-0084).
Its first sources, input and not rules:
- the concept, concept/, its five chapters, in git at 71c1fcdc (PLAN.md, the concept split's Plan Step, decisions A and B). concept/ stays shipped, kept as it stood then, and changes only when a term it uses changes here (knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md §3, The layers, the Backend Kit's item 5);
- the concept's Names, delivery/method/docs/glossary/method.md, The concept's, in git at 71c1fcdc, for its Defined Terms;
- the three Agent Skills of the stack, cbc-bootstrap, infra-establish and infra-serve, and the cbc-slice Agent Skill's System Readiness, in git at a9042901, for §7.
What stands on it: knowledge/problem-domain-ideas/cbc-backend-design/cbc-design-in-cbc-backend-design.md, its Problem Domain Idea of CBC backend design, which points here and never retells it.
How it is edited:
- It gives no example from one Problem Domain's work. Its examples are its Problem Domain Ideas'.
- Its sections keep the concept's words, but for a word bound to one kind of system.
-->

This document says how a system is designed by CBC, correctness by construction, for no one kind of system. It names no Problem Domain: each Problem Domain Idea adapted from it says what its kind of system adds, and gives the examples.

## 1. Its Defined Terms

- **CBC Framing:** the first part of the work: an idea turned into a defined system on paper, before anything is built and before any technology choice.
- **CBC Framing Export:** one of the three things CBC Framing produces, whatever their recorded form: the CBC Framing Intent, the System Definition and the Invariant Slice Registry.
- **CBC Framing Intent:** the first CBC Framing Export: the Falsifiable Promise, and the purposes refused.
- **CBC Inversion:** asking what must never happen before asking what a system should do: the System Guarantees come first, the structure is derived from them, and the features come last.
- **Enemy Census:** the list of Enemy Facts, done when fresh attempts to attack it stop finding anything new.
- **Enemy Collision:** one Enemy Fact set against one System Possession, to see what dies.
- **Enemy Collision Kill:** what dies in an Enemy Collision, named without its cure.
- **Enemy Fact:** one attackable fact about something beyond the system's control: it can vanish, duplicate or lie.
- **Escape Hatch:** the second way CBC design fails: a side path goes around the single enforced path, and a System Guarantee stops being true, unseen.
- **Falsifiable Promise:** one commitment about the facts the system is the single authority on, made to a named audience, whose breaking can be imagined concretely.
- **Invariant Slice:** the second part of the work, and its unit: one System Never-Event from the System Guarantee Inventory, taken from specification to a Structural Wall, and closed when it survives the adversity that attacks it.
- **Invariant Slice Registry:** the third CBC Framing Export: the work cut into Invariant Slices, each one invariant to be made real, in an order that evidence may change.
- **Layered System:** the world model of CBC design: five nested layers, from the environment the system lives in to what emerges between its Responsibility Areas.
- **Responsibility Area:** one of the system's internal divisions by ownership, LAYER-3-AREAS; made only when the Enemy Collisions force it.
- **Structural Wall:** what makes one System Guarantee impossible to break, not merely detected. Each System Guarantee gets the strongest one available, ranked by who can violate it.
- **System Definition:** the second CBC Framing Export: the system's authority, boundary, adversary and owners.
- **System Guarantee:** a System Never-Event stated against a named source of adversity, and held by structure.
- **System Guarantee Erosion:** the first way CBC design fails: new features are added without the System Guarantees they might now break being checked again.
- **System Guarantee Inventory:** the Falsifiable Promise's negation space: the few System Never-Events whose breaking is expensive or irreversible, each against a named adversity.
- **System Layer:** one of the Layered System's five layers, LAYER-1-ENVIRONMENT to LAYER-5-INTERACTION.
- **System Never-Event:** a thing that must never happen in the system.
- **System Possession:** a fact or responsibility the system must own, since someone else owning it could break the Falsifiable Promise.
- **Testing Theater:** the third way CBC design fails: System Guarantees drift out of structure and back into tests, which sample where structure forbids.
- **Theory Swamp:** the fourth way CBC design fails: deep rigor tried before the layers have made the problem small.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Backbone Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |

## 2. The CBC Inversion

In one sentence: a system is what it promises about a hostile world; design is the derivation, in dependency order, of the structures that make breaking that promise impossible — and of nothing else.

This discipline asks ***"what must never happen?"*** first. Most systems are designed the other way, by asking *"what should it do?"* and listing features. Correctness, if it appears at all, is added afterwards as a quality attribute: tests, monitoring, fixes.

From the System Never-Events, everything else is derived:

- **System Guarantees** are the System Never-Events, each stated against a named source of adversity.
- **Structure** is derived from the System Guarantees: each System Never-Event gets one Structural Wall that makes it *impossible*, not merely detected.
- **Features** come last, as the minimal surface needed to keep the Falsifiable Promise real.

The direction of derivation is the whole point:

    world → Falsifiable Promise → System Guarantees → structure → features → construction

never the reverse. A feature list is an *output* of the design, not its input.

One corollary follows immediately: the surface stays deliberately **feature-thin**. Every feature added is new attack surface against the system's own System Guarantees. The depth of the System Guarantees is the visible product. Staying small is discipline, not taste.

## 3. What kind of thing it is

It is a *design discipline* — not a process framework, and not a technique. The distinction decides what counts as following it:

- A **technique** can be applied locally without changing how you think. The discipline cannot. Its unit is the *ordering of questions*. It is violated by asking them out of order, even when every individual answer is good.
- A **process framework** prescribes activities, roles, artifacts, cadence. The discipline prescribes none of these. Any form that records the answers in dependency order satisfies it; any that doesn't, doesn't.

Its nearest relative is test-first development: a small inversion of question order that, held consistently, reorganizes everything downstream of it.

## 4. The Layered System

The discipline has exactly two components, and is defined by the two together:

- **The world model, the Layered System:** a containment description of reality, in five layers (§4.1 to §4.5).
- **The way of thinking, the CBC Inversion:** at every layer, the first question is negative: what must never happen here, given what the surrounding layer throws at it. Positive behavior is whatever minimal surface makes the negative commitments hold.

The pair: the CBC Inversion without the layers has nowhere to stand. A System Never-Event is only meaningful relative to a described world. Asked in a vacuum, it produces slogans or endless theorizing. The layers without the CBC Inversion are just an architecture documentation format. The thing being defined here is the pair.

The Layered System is five nested boxes. The layering is not administrative. Each layer produces the precondition the next one needs to be a well-posed question at all.

In the drawing, an area is a Responsibility Area.

```
LAYER-1-ENVIRONMENT   Environment            the world the system lives in — outside its control
LAYER-2-SYSTEM        System of Interest     the thing being built: responsibility, boundary, authority
LAYER-3-AREAS         Responsibility Areas   the system's internal divisions by ownership
LAYER-4-PROBLEMS      Local Problems         bounded problems inside one area: invariants under adversity
LAYER-5-INTERACTION   Interaction            what emerges when areas interact; correctness across them

containment:  LAYER-1-ENVIRONMENT surrounds LAYER-2-SYSTEM
              LAYER-2-SYSTEM contains LAYER-3-AREAS
              each area in LAYER-3-AREAS contains its LAYER-4-PROBLEMS
              LAYER-5-INTERACTION is not "below" LAYER-4-PROBLEMS — it lives between the areas
```

### 4.1 Environment

LAYER-1-ENVIRONMENT is everything outside the system's control, the system's own parts failing among it. It is described as *hostile*: things vanish, duplicate, and lie. The description must be made of facts you can attack with, not generalities.

The environment description also records what is deliberately *not* defended against — assumptions explicitly accepted as trust. An assumption written down is a decision; an assumption left implicit is a surprise waiting.

Why the layer exists: without a described environment, System Guarantees have no adversary and collapse into slogans. A System Never-Event means nothing until you can say what tries to cause it.

### 4.2 System of Interest

LAYER-2-SYSTEM is the thing being built, defined by three properties:

- **Authority**: which facts this system is the single authority on.
- **Falsifiable Promise**: one commitment about those facts, made to a named audience. Falsifiable means the breaking scenario can be imagined concretely. That property is what separates a Falsifiable Promise from a mission statement.
- **Boundary**: everything crossing from outside gets checked at the door.

Why the layer exists: without a boundary, you defend against everything. That job has no end, and ends in the Theory Swamp. The boundary gives defense a finite task; the Falsifiable Promise gives the whole design something to be derived *from*.

### 4.3 Responsibility Areas

LAYER-3-AREAS is the interior, partitioned by one rule: **every fact has exactly one owner.** Often the right answer is a single Responsibility Area. That is a confirmed answer, not a gap. Keeping the partition small is a design decision, not a limitation.

Why the layer exists: an invariant is only enforceable if exactly one place answers for it. Without the ownership partition, every invariant is everyone's job — which means no one's.

### 4.4 Local Problems

LAYER-4-PROBLEMS holds, inside each Responsibility Area, bounded problems small enough to be *closed* — an invariant that must hold, the specific adversity that attacks it, and a structure that ends the question. Small on purpose: the layers above made them small.

Why the layer exists: without problems this size, there is nothing concrete to construct correctly. Local correctness becomes checkable only when the problem fits in one head.

### 4.5 Interaction

LAYER-5-INTERACTION is the correctness no single Responsibility Area can own: what emerges *between* the parts — ordering across Responsibility Areas, agreement between owners, the whole being right when every part is. Empty by construction when LAYER-3-AREAS is a single Responsibility Area.

Why the layer exists: skipping it is the signature failure of teams who did LAYER-4-PROBLEMS well — correct parts, wrong whole. Naming the space between the Responsibility Areas gives emergent wrongness somewhere to be owned. It is where most real incidents live.

### 4.6 Two readings to keep apart

**Containment is not work order.** The boxes nest from LAYER-1-ENVIRONMENT to LAYER-5-INTERACTION, and that is the right order for *presenting* a system. It is not the order the design work runs in. Deriving the layers has its own order, starting from the Falsifiable Promise. That order belongs to CBC Framing (§6.2).

**Layers are not architecture.** The Layered System says what must be answerable and by whom. It does not say what must be built: the same layer description can rightly be built in more than one shape.

## 5. What the design produces

What the discipline actually produces: not documents, which only carry them, but *objects*, whatever their recorded form. Five of them, in dependency order, and then the hierarchy that decides whether a System Guarantee is real.

### 5.1 The Falsifiable Promise

A short, human-readable, **falsifiable** statement of what the system is answerable for. One sentence, one claim, for a named audience.

Falsifiable is the word that matters: you can construct, concretely, the scenario in which the Falsifiable Promise is broken. A mission statement is not one: nothing could ever count as breaking it, so nothing can be derived from it.

### 5.2 The described adversary

The environment's ways of being hostile, written as attackable facts: what can vanish, duplicate, or lie, plus the assumptions explicitly accepted as trust rather than defended against. It is what the Falsifiable Promise is defended against. Without it, the System Guarantees below have nothing to be tested against.

### 5.3 The System Guarantee Inventory

The Falsifiable Promise's negation space: the small set of System Never-Events, each meaningful against a named adversity. A System Never-Event with no named adversary is a slogan; one with no relation to the Falsifiable Promise is scope creep presented as safety.

Small is the aim. The System Guarantee Inventory is the few invariants whose violation is expensive or irreversible. That is where the rigor goes.

### 5.4 The ownership map

For every fact, one owner; for every System Guarantee, one **Structural Wall**. Each System Guarantee is assigned exactly one Structural Wall, the strongest available. The Structural Walls are ranked by *who can violate them*: the strongest binds every path, future ones included; a weaker one binds only what goes through it, or reaches it; the weakest, review and hope, bind no one.

Every Structural Wall leaves someone unbound: whoever can remove it. So the described adversary says who besides the system may change what it holds, trusted or defended against. Each Structural Wall is assigned against that answer. A single checked entry path is a Structural Wall only where the assumptions accepted as trust name it the only way in; elsewhere "single" is a hope.

A Structural Wall refuses by withholding as well as by checking. Whoever holds no right to an act is refused it on every path they use. That is the strongest Structural Wall for an act that must never happen.

Carefulness is not a Structural Wall. It is the absence of one. A System Guarantee whose owner is carefulness is a design defect, flagged before implementation, not discovered after.

### 5.5 The derived surface

The feature set comes out of the design, as an *output*. Each feature carries its justification against the Falsifiable Promise: it exists because some commitment cannot be kept without it. A feature that cannot say which System Guarantee it serves is a candidate for refusal, and refusals are decisions worth stating, not omissions.

### 5.6 Prevention over detection

Running through all five objects is one inherited conviction: errors should be *prevented by structure*, not found by search. Tests sample; structure forbids. A test can show the invariant surviving one attack; only a Structural Wall makes the attack meaningless. This is why a System Guarantee moving out of structure and into tests is a loss even when the tests pass. The System Guarantee has moved from structure to sampling.

## 6. CBC Framing

The first part of the work: turning an idea into a defined system — on paper, before anything is built and before any technology choice. CBC Framing ends when the Falsifiable Promise is stated, the world is described, ownership is settled, and the work is cut into Invariant Slices. This section says *what CBC Framing is*. The procedural detail of running it is left outside this idea.

### 6.1 Why paper first

The cheapest place to find a design flaw is a description, not the built system. But CBC Framing is not "write a design doc": a blank page prescribes nothing. CBC Framing is a fixed sequence of questions, each of which produces the input the next one needs. Skipping ahead doesn't save time; it produces answers to questions that weren't well-posed yet.

### 6.2 The derivation order

CBC Framing starts from the Falsifiable Promise, because the Falsifiable Promise is the filter every other question needs. The Layered System presents outside-in: environment first, then the system, then its interior. CBC Framing does **not** derive in that order:

**Choose the Falsifiable Promise.** One sentence, one claim, falsifiable, worth proving, for a named audience. A candidate Falsifiable Promise that is really a feature is rejected. A second genuine purpose means the CBC Framing Intent, the document that states the Falsifiable Promise, is overloaded, and one must be chosen. This is the hardest step. Everything else is downstream of it.

**Decide what must be ours.** For each candidate fact or responsibility, one test: *if someone else owned this, could they break our Falsifiable Promise?* Yes means it's a System Possession. No means it's refused — deliberately, as a decision, not a leftover. This fixes the system's authority and boundary.

**Take the Enemy Census.** Follow one piece of the system's work through its whole life. Everything beyond the system's control is an actor. For each: can it vanish, duplicate, or lie? The Enemy Census collects Enemy Facts, attackable facts, not generalities. It is done not when it feels complete but when fresh attempts to attack the list stop finding anything new.

**Run the Enemy Collisions.** Each Enemy Fact against each System Possession: what dies? The output names the **Enemy Collision Kill**, never the cure. Mechanisms chosen here would be mechanisms chosen before the problem is understood.

**Sort into Responsibility Areas — only if forced.** If the Enemy Collisions genuinely demand separate owners, partition; if one owner covers everything, that is a confirmed answer. Then, and only if there is more than one Responsibility Area, examine where each two of them meet, for the correctness no single owner can hold.

**Cut into Invariant Slices.** The Enemy Collisions become an Invariant Slice Registry, each Invariant Slice one invariant to be made real. The Invariant Slice Registry's ordering is an expectation, not a commitment. Evidence from built Invariant Slices is allowed to reorder what remains.

### 6.3 Why this order

The Falsifiable Promise comes first because "ours or not ours" is unanswerable without it. The Enemy Census comes before the interior partition. The partition should be *forced by Enemy Collisions*, not sketched from intuition: Responsibility Areas invented before the adversity is known are org charts, not ownership. The two changes of order, the Falsifiable Promise before the environment and the Enemy Collisions before the Responsibility Areas, are what make CBC Framing a derivation instead of a documentation exercise.

### 6.4 What CBC Framing produces

Three CBC Framing Exports, whatever their recorded form: the **CBC Framing Intent** (the Falsifiable Promise and the purposes refused), the **System Definition** (authority, boundary, adversary, owners), and the **Invariant Slice Registry** (the work, cut into invariants). Nothing in them names a means of building. Technology arrives only after CBC Framing, each choice answerable to the Invariant Slice Registry it must serve, never the other way around.

## 7. Ready for an Invariant Slice

Between CBC Framing and the first Invariant Slice, the means of building arrive. This section says what must stand before an Invariant Slice is worked, and why. It names what must be true, never the activities. How each thing is made to stand is left to the Problem Domain and the work.

### 7.1 Means chosen from need

Technology arrives only after CBC Framing (§6.4). Each means of building is chosen for what the Invariant Slices' adversities demand the proof be able to do. A means no Invariant Slice needs is refused, and the refusal is stated with its reason. Among the means that serve, the builders' fluency and the readers' decide: the System Guarantees should be the visible work, not a new tool.

A means needed later goes through the same question when it is needed, never before. "We will probably need it" is not a need.

### 7.2 The walls' ground

The place a Structural Wall will live is real before any Invariant Slice, and the proof reaches it. A stand-in is never enough there: evidence against a stand-in proves the stand-in.

The means carry rules of their own, such as who may change the structure of what the system holds. They are not System Guarantees: no audience was promised them. The Structural Walls stand on them. So each is held as a System Guarantee is: by the strongest enforcement the means offer, never by carefulness (§5.4). Each is seen to refuse an attempt before anything is built on it.

### 7.3 What the proof can do

The proof can create the adversity the next Invariant Slice names. Only that one: a later Invariant Slice's adversity is checked when that Invariant Slice comes. The proof starts the system in the form the system ships. A proof against a form nobody runs proves nothing about the form that runs.

The proof can also fail. With a Structural Wall removed, in a state that never lands, the proof goes red. A proof that has never failed proves nothing when it passes. While no Structural Wall stands yet, this is shown inside the first Invariant Slice, before its wall stands.

### 7.4 Nothing ahead of need

Nothing the Falsifiable Promise does not need stands yet: no feature, and no stored structure before its invariant. A stand-in feature that gives the proof something to attack is scaffolding, removed at the first Invariant Slice.

### 7.5 The readiness check

Invariant Slice work begins only when all of this stands. It is checked against what stands, never against a report. The check runs again at every Invariant Slice, for the adversity that Invariant Slice names.

## 8. The Invariant Slice

The second part of the work, and the unit of construction: **one invariant made real, end to end.** Not a feature, nor a batch of tasks — one System Never-Event from the System Guarantee Inventory, taken from specification to a Structural Wall, proven to survive its specific attack. This section says what an Invariant Slice is. The procedural detail of working one is left outside this idea.

### 8.1 Why the invariant is the unit

Cutting by invariant keeps the derivation direction intact all the way into what is built. Every unit of work is a System Guarantee becoming enforceable. The feature surface grows only as a side effect, where a System Guarantee needs somewhere to live. Cutting work by feature brings back the order the discipline exists to reverse: features first, correctness later.

An Invariant Slice is *closed* when its invariant demonstrably survives the adversity that attacks it. Closed means the question is over: the Structural Wall stands, the proof exists, and later work is allowed to build on it without re-arguing it.

### 8.2 The four phases

**Specify.** State what must hold and what attacks it — the invariant and its named adversity, taken from CBC Framing. No mechanisms. A specification that names a mechanism has answered the next phase's question in this one. The mechanism was then chosen before the requirement was fully stated.

**Plan.** Choose the mechanism, and say why it beats *that* attack, not why it is good in general. The Structural Wall is picked from the ranking of Structural Walls, the strongest available. Choosing a weaker Structural Wall than possible is a decision that needs a stated reason.

**Build.** The mechanism, plus the proof: a test that ***creates* the attack** and shows the invariant surviving. This test is the defining deliverable of the Invariant Slice, and the one most projects skip. An attack-creating test is different in kind from a correctness test. It doesn't check that the system does the right thing: it creates the hostile world and checks that the wrong thing has become impossible.

**Document.** The claim and its proof, kept readable: what is promised, what Structural Wall holds it, and how it was shown to survive. The Invariant Slice then stays closed for a reader months later, not just for the person who built it.

### 8.3 The proof standard

Structure forbids; tests sample. The Invariant Slice does not pretend otherwise. The attack-creating test is not the Structural Wall; it is the *demonstration that the Structural Wall exists*. If the Structural Wall is ever weakened and only the test remains, the System Guarantee has silently moved from structure to sampling. The Invariant Slice is then no longer closed, whatever the tests say.

### 8.4 Invariant Slices and the whole

The Invariant Slice Registry orders the Invariant Slices, but the ordering is re-decided as evidence arrives. A built Invariant Slice is allowed to teach that the next expected one is wrong, split, or unnecessary. And a closed Invariant Slice is not immune to the future: a later change touching the state it governs re-opens the question of whether its Structural Wall still holds. Closed means proven, not forgotten.

## 9. Where it comes from

None of the parts are new:

- Bounded contexts (domain-driven design) built the same ownership walls against language drift.
- SLOs (site reliability engineering) made promises explicit and falsifiable.
- Threat modeling already asks first what must never happen.
- Design-before-code culture found that the cheapest place to catch a flaw is a document.
- The academic correctness-by-construction lineage owns "errors prevented by structure, not found by search."

Each of those practices covers one part and stops:

- threat modeling produces adversity but no boundary;
- bounded contexts produce boundaries but no guarantees;
- SLOs state guarantees but no enforcement;
- design-before-code culture puts the flaw in a document, but does not say what the document must hold;
- the correctness-by-construction lineage enforces but doesn't say where specifications come from.

What is claimed as original here is the **composition**. These are not five practices but five phases of one derivation. One question organizes them: *what must never happen, and what structure makes it impossible*. Each phase asks it in its own vocabulary.

## 10. What it is not

- **Not universal.** It prices correctness above speed of exploration. For throwaway work, experiments, and low-stakes tools, iterate-and-fix is cheaper and not wrong. The discipline earns its cost when breaking the Falsifiable Promise is expensive or irreversible (money, safety, trust), or when the system will live long. A method that does not know its limits is a slogan.
- **Not formal methods.** It keeps the stance of the correctness-by-construction lineage while dropping universal proof. Rigor is chosen, not applied everywhere: it goes to the few invariants whose violation is expensive or irreversible.
- **Not architecture.** Two teams following it could build two different shapes from the same design. It constrains what must be *answerable*, not what must be *built*.

## 11. How it fails

The known failure modes, named so they can be caught:

- **System Guarantee Erosion.** New features ship without re-checking the System Guarantees they might now violate.
- **Escape Hatch.** A side path goes around the single enforced path. The System Guarantee stops being true, and nobody sees it.
- **Testing Theater.** System Guarantees drift out of structure and back into tests. Tests sample; structure forbids.
- **Theory Swamp.** Deep rigor is tried before the layers have made the problem small. It theorizes about a world not yet bounded.

## 12. Open questions

None is open now. A question joins this list when work meets one, and leaves it once its answer is in the text above.
