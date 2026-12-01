# CBC design, in CBC backend design

<!--
What it is: a Problem Domain Idea of CBC backend design, the Backend Repos' Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.2, The Problem Domain layer).
What it stands on: knowledge/backbone-ideas/cbc-design.md, the Backbone Idea it is adapted from. It adapts that document, and never retells it.
What stands on it: the Backend Kit's Adapted Cases for CBC system design, in knowledge/adapted-cases/cbc-backend-design/cbc-system-design/.
Its place in the repo: knowledge/problem-domain-ideas/cbc-backend-design/ (ADR-0084). It is kept in the Maintainer Repo, and never copied to a Backend Repo.
Its first sources, input and not rules:
- the concept, concept/, its five chapters, in git at 71c1fcdc: its examples and its claims bound to software (PLAN.md, the concept split's Plan Step, decision B). concept/ stays shipped to each Backend Repo, kept as it stood then, and changes only when a term it uses changes here (knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md §3, The layers, the Backend Kit's item 5);
- the three Agent Skills of the stack, cbc-bootstrap, infra-establish and infra-serve, and the cbc-slice Agent Skill's System Readiness, in git at a9042901, for §7.
How it is edited: its sections follow CBC design's, and hold only what a backend adds to each. No Rules paragraphs, as in CBC design: the concept states its rules in its sentences.
-->

This document is CBC design in the Backend Repos' Problem Domain: what a backend adds to it, and its examples. How a system is designed by CBC, for no one kind of system, is CBC design's (`knowledge/backbone-ideas/cbc-design.md`). Each section below names the section of CBC design it adds to; a section of CBC design that a backend adds nothing to has none here.

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| CBC Framing | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| CBC Framing Export | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| CBC Inversion | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| Enemy Census | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| Enemy Collision Kill | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| Escape Hatch | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| Falsifiable Promise | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| Invariant Slice | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| Layered System | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Structural Wall | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| System Guarantee | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| System Never-Event | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |
| Testing Theater | `knowledge/backbone-ideas/cbc-design.md` §1, *Its Defined Terms* |

## 2. The CBC Inversion

What a backend adds to the CBC Inversion (`knowledge/backbone-ideas/cbc-design.md` §2, *The CBC Inversion*).

Its System Never-Events are such as these: money counted twice; an order created twice; a stale answer shown as fresh.

In software, the correctness added afterwards is tests, monitoring and bug fixes.

The derivation ends in code:

    world → Falsifiable Promise → System Guarantees → structure → features → code

## 3. What kind of thing it is

A technique, such as "use database constraints", can be applied locally without changing how you think (`knowledge/backbone-ideas/cbc-design.md` §3, *What kind of thing it is*).

## 4. The Layered System

What a backend adds to the Layered System (`knowledge/backbone-ideas/cbc-design.md` §4, *The Layered System*).

LAYER-1-ENVIRONMENT holds users, networks, other systems, and the system's own process crashing. Its description is made of facts you can attack with, such as "responses get lost", not generalities, such as "networks are unreliable". "Never lose an order" means nothing until you can say what tries to lose it (CBC design §4.1, *Environment*).

Layers are not architecture: the same layer description can rightly become a monolith or a set of services (CBC design §4.6, *Two readings to keep apart*).

## 5. What the design produces

What a backend adds to what the design produces (`knowledge/backbone-ideas/cbc-design.md` §5, *What the design produces*).

### 5.1 The examples

*"One submission becomes exactly one recorded order, no matter how many times it arrives"* is a Falsifiable Promise: you can picture the duplicate slipping through. *"A reliable order platform"* is a mission statement: nothing could ever count as breaking it (CBC design §5.1, *The Falsifiable Promise*).

A System Never-Event against a named adversity: "The same submission is never recorded twice — *against* retries and duplicated deliveries" (CBC design §5.3, *The System Guarantee Inventory*).

### 5.2 Structural Wall ranks

In a backend, the Structural Walls, ranked strongest to weakest (CBC design §5.4, *The ownership map*):

    the store's refusal
      (a constraint, a right withheld)
    → type system
    → single checked entry path
    → runtime check
    → code review
    → hope

Who each binds:

- the store's refusal binds every code path ever written, including future ones;
- the type system binds everything that compiles;
- a single checked entry path binds everything that goes through the door;
- a runtime check binds only the paths that reach it;
- code review and hope bind no one.

The store's owner can drop a constraint or grant a right back; a single checked entry path binds only while nothing writes around the door. So the described adversary says who besides the system may write what it stores, trusted or defended against. A single checked entry path is a Structural Wall only where the assumptions accepted as trust name it the only writer.

The store refuses by withholding as well as by checking. An identity that holds no right to an operation is refused it on every path that uses that identity. That is the strongest Structural Wall for an operation that must never happen.

"All the code being careful" is not a Structural Wall (CBC design §5.4, *The ownership map*).

A System Guarantee moving out of the store's refusal and into a test suite is a loss even when the test is green (CBC design §5.6, *Prevention over detection*).

## 6. CBC Framing

What a backend adds to CBC Framing (`knowledge/backbone-ideas/cbc-design.md` §6, *CBC Framing*).

CBC Framing comes before any code. The cheapest place to find a design flaw is a description, not a codebase (CBC design §6.1, *Why paper first*).

The Enemy Census follows one request through its whole life (CBC design §6.2, *The derivation order*).

An Enemy Collision Kill is named, never its cure: "a retry lands twice and the order exists twice," not "add an idempotency key" (CBC design §6.2).

Nothing in the CBC Framing Exports names a language, a store, or a framework (CBC design §6.4, *What CBC Framing produces*).

## 7. Ready for an Invariant Slice

What a backend adds to what stands before an Invariant Slice (`knowledge/backbone-ideas/cbc-design.md` §7, *Ready for an Invariant Slice*).

The means are a language, a framework, a store, and the services around them, such as a cache or a queue. A cache or a queue no Invariant Slice's evidence needs is refused, with its reason (CBC design §7.1, *Means chosen from need*).

The store the Structural Walls will live in is provisioned, and reachable from the tests. It is never mocked: the strongest Structural Walls, a unique constraint or an atomic conditional update, are how the store behaves (CBC design §7.2, *The walls' ground*).

The store's own rule: the running application never changes the store's structure. Structure changes only by versioned migrations, run outside the application, as an identity of their own. The application connects as an identity that can change rows and nothing else. The store's grants enforce it. A structure change attempted as the application's identity is seen refused (CBC design §7.2).

The proof creates the adversity through the real door: many truly concurrent requests at one endpoint; a request replayed, or a duplicate after a lost response; the process killed mid-write, then restarted (CBC design §7.3, *What the proof can do*).

The proof starts the system as it ships: a plain process from the build's output, or the image when an image ships. When the system runs as more than one instance, the proof starts at least two, as separate processes against one store. A race inside one process could pass on a lock that two real instances do not share (CBC design §7.3).

Before the first Invariant Slice, the system is a skeleton. It builds, starts, answers a health check, and reaches the store as the application's identity. Its one endpoint, a probe the proof can attack, carries no business meaning, and is deleted at the first Invariant Slice. No table exists before its invariant (CBC design §7.4, *Nothing ahead of need*).

## 8. The Invariant Slice

What a backend adds to the Invariant Slice (`knowledge/backbone-ideas/cbc-design.md` §8, *The Invariant Slice*).

An Invariant Slice is not a feature, not a screen, not a sprint's worth of tickets. Cutting by invariant keeps the derivation direction intact all the way into code (CBC design §8.1, *Why the invariant is the unit*).

A specification that says "use a unique constraint" has answered the next phase's question in this one (CBC design §8.2, *The four phases*, Specify).

The proof is a test in code that creates the attack. It hammers the endpoint concurrently, injects the duplicate, or kills the process mid-write. It doesn't check that the code does the right thing (CBC design §8.2, Build).

## 9. What it is not

What a backend adds to what CBC design is not (`knowledge/backbone-ideas/cbc-design.md` §10, *What it is not*).

For throwaway code, experiments, and low-stakes tools, iterate-and-fix is cheaper and not wrong.

Two teams following it could produce a monolith and a set of services from the same design.

## 10. How it fails

What a backend adds to how CBC design fails (`knowledge/backbone-ideas/cbc-design.md` §11, *How it fails*).

- **The Escape Hatch, in a backend:** an admin path or a raw script goes around the single enforced code path.
- **Testing Theater, in a backend:** System Guarantees drift out of structure and back into test suites.

## 11. Open questions

None is open now. A question joins this list when work meets one, and leaves it once its answer is in the text above.
