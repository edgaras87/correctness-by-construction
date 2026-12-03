# Defined Terms, in CBC backend design

<!--
What it is: a Problem Domain Idea of CBC backend design, the Backend Repos' Problem Domain, and its one home (knowledge/backbone-ideas/layers-of-knowledge.md §3.2, The Problem Domain layer). Still a draft and a trial: practice changes it.
What it stands on: knowledge/backbone-ideas/defined-terms.md, the Backbone Idea it is adapted from. It adapts that document, and never retells it.
What stands on it: the Backend Kit's terms text, knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md; and the Record Stub of a Backend Repo's own terms text, knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/own-defined-terms/defined-terms.md.
Its place in the repo: knowledge/problem-domain-ideas/cbc-backend-design/ (ADR-0084). It is kept in the Maintainer Repo, and never copied to a Backend Repo.
Why it is written: ADR-0088, decision 9.
How it is edited: a trial, as in the layers of knowledge: a section's rules close it, in a last paragraph marked Rules, and govern that section.
-->

This document says how the Backend Kit's texts mark, define and find their Defined Terms, as a Backend Repo reads them, and where a Backend Repo defines its own. It is the Backbone Idea of Defined Terms adapted to CBC backend design, from `knowledge/backbone-ideas/defined-terms.md`.

## 1. Its Defined Terms

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Backbone Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Copy Change | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Defined Term | `knowledge/backbone-ideas/defined-terms.md` §1, *Its Defined Terms* |
| Kit Copy | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Problem Domain Idea | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Record Stub | `knowledge/problem-domain-ideas/cbc-backend-design/records-in-cbc-backend-design.md` §1, *Its Defined Terms* |

## 2. Where a Backend Repo finds one

A Backend Repo works by its Kit Copies, and cannot see the Maintainer Repo (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §3.5, *Deliver the Kit Update*). A Kit Copy that pointed at a Defined Term's home in the Maintainer Repo would point at nothing it can open.

Defined Terms says a Defined Term is defined in one text, and every other text points there (`knowledge/backbone-ideas/defined-terms.md` §4, *Where it is defined*). Here that rule is narrowed, and marked: a Backend Repo cannot follow a pointer to the Maintainer Repo, so its Kit Copies read each definition in the Backend Kit's terms text, adapted from its one home and checked whenever that home changes (`knowledge/backbone-ideas/change-knowledge.md` §4, *The arrows*, its **Rules**).

Some Defined Terms are defined by no text under `knowledge/`: the names the Backend Kit gives its own steps and outputs. They belong to the Backend Kit's work, not to an idea, so the terms text is their home.

**Rules:**

- Every Defined Term a Kit Copy uses is defined in the Backend Kit's terms text. A Kit Copy points there, never at the Maintainer Repo.
- Each entry is adapted from its Defined Term's one home, and is never changed on its own. The terms text names that home for each entry, so a change there finds it.
- A Defined Term no text under `knowledge/` defines has the terms text as its home, and its entry says so: "Its home: this text."
- The terms text holds only the Defined Terms the Backend Kit's texts use. An entry is added with the first Adapted Case that uses it.

## 3. A Backend Repo's own terms

A Backend Repo coins Defined Terms of its own as it works: CBC Framing names the things it defines. Defined Terms says a Defined Term is defined in one text, at the highest layer it holds (`knowledge/backbone-ideas/defined-terms.md` §4, *Where it is defined*). One a Backend Repo coins holds in that Backend Repo alone. It cannot go into the Backend Kit's terms text, a Kit Copy that changes only by a Copy Change (`knowledge/problem-domain-ideas/cbc-backend-design/change-knowledge-in-cbc-backend-design.md` §2, *Changing a Kit Copy*).

So a Backend Repo keeps a terms text of its own, as the names of the Backend Kit's own work have the Backend Kit's terms text for their home. It is born as a Record Stub, in the form of the Backend Kit's terms text, and is the Backend Repo's own from then on.

Whether the Maintainer Repo takes such a Defined Term into its layers is not this document's. A Backend Repo hands nothing over for its own texts (`knowledge/problem-domain-ideas/cbc-backend-design/new-knowledge-in-cbc-backend-design.md` §3, *What it sends*), and how the Maintainer Repo finds them is open in Change knowledge (`knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §6, *Open questions*, question 5).

**Rules:**

- A Defined Term a Backend Repo coins is defined in its own terms text, `docs/defined-terms.md`, in the commit that first uses it. Its entry says "Its home: this text."
- The Backend Repo's terms text is written in the form of the Backend Kit's: alphabetical, each entry a list item, the Defined Term in bold, a colon, its definition.
- Before a Backend Repo defines one, it searches both terms texts for its words. A hit is a collision, and the Backend Repo's new name changes.
- The Backend Kit's terms text holds none of a Backend Repo's own Defined Terms.

## 4. The mark

A Defined Term is marked so a reader tells it apart from plain words (`knowledge/backbone-ideas/defined-terms.md` §2, *Why it is marked*). In a Backend Repo it is read in Markdown, by the agent and its human.

**Rules:**

- A Defined Term is two or more words, each capitalized.
- It is bold once, where a terms text defines it, and nowhere else.

## 5. Finding one

An agent opens a whole file unless told otherwise, and the terms text grows with the Backend Kit.

**Rules:**

- A definition is found by a search of the two terms texts, the Backend Kit's and the Backend Repo's own, for the Defined Term in bold.

## 6. Open questions

None is open now. A question joins this list when work meets one, and leaves it once its answer is in the text above.
