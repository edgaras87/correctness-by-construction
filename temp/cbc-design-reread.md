# CBC design: the idea reread

<!-- The list of the idea-reread Approach on Trial, stage 3, for the
     concept split's Plan Step (PLAN.md). Deleted at the Approach on
     Trial's close; git keeps it. -->

Read: CBC design, `knowledge/backbone-ideas/cbc-design.md`, whole; then
CBC design, in CBC backend design,
`knowledge/problem-domain-ideas/cbc-backend-design/cbc-design-in-cbc-backend-design.md`,
whole, beside it. The four questions asked of both; question 2 asked
of the Backbone Idea as "does it hold anything only one Problem Domain
holds?".

## CBC design

### R1. "care and hope"

- **File:** CBC design §5.4, *The ownership map*.
- **Quote:** "the weakest, care and hope, bind no one."
- **Question:** 4. The concept's weakest ranks are code review and
  hope. Care is not one of them: carefulness is the next paragraph's
  claim, that it is no Structural Wall at all.
- **Recommendation:** fix: "the weakest, review and hope, bind no one."
- **Ending:** fixed as recommended, on the reviewer's word.

Asked and not found: question 2 on §3's test-first development and
§8's named practices, which stay by decision D; question 1 on §8,
which says where the idea comes from, not what happened in a project.

## CBC design, in CBC backend design

### R2. A retold claim on the unbound

- **File:** §5.2, *The ranking of Structural Walls*.
- **Quote:** "Whoever can remove a Structural Wall is left unbound by it."
- **Question:** 2. It retells CBC design §5.4: "Every Structural Wall
  leaves someone unbound: whoever can remove it." Nothing in it is a
  backend's.
- **Recommendation:** fix: cut it. The paragraph opens on "The store's
  owner can drop a constraint", its Fact Reference to CBC design §5.4
  kept.
- **Ending:** fixed as recommended, on the reviewer's word.

### R3. A retold claim on carefulness

- **File:** §5.2.
- **Quote:** "It is the absence of one."
- **Question:** 2. It retells CBC design §5.4, word for word. The
  backend part is the quote before it, "All the code being careful".
- **Recommendation:** fix: cut it, and give the line its Fact Reference
  to CBC design §5.4.
- **Ending:** fixed as recommended, on the reviewer's word.

### R4. A retold half on the attack test

- **File:** §7, *The Invariant Slice*.
- **Quote:** "it creates the hostile world and checks that the wrong
  thing has become impossible"
- **Question:** 2. It retells CBC design §7.2, Build. The backend part
  is the half before it, "It doesn't check that the code does the
  right thing".
- **Recommendation:** fix: cut the retold half.
- **Ending:** fixed as recommended, on the reviewer's word.

### R5. A retold sentence on how most systems are designed

- **File:** §2, *The CBC Inversion*.
- **Quote:** "Most software is designed the other way, by asking what
  it should do and listing features. Its correctness, if it appears at
  all, comes afterwards: tests, monitoring, bug fixes."
- **Question:** 2. It retells CBC design §2. What a backend adds is
  two words: "software" and "bug fixes".
- **Recommendation:** fix: "In software, the correctness added
  afterwards is tests, monitoring and bug fixes."
- **Ending:** fixed as recommended, on the reviewer's word.

### R6. A retold sentence on the proof standard

- **File:** §7.
- **Quote:** "If the Structural Wall is weakened and only the test
  remains, the Invariant Slice is no longer closed, whatever the test
  suite says."
- **Question:** 2. It retells CBC design §7.3. What it adds is "the
  test suite" for "the tests", which a backend reader takes as meant.
- **Recommendation:** fix: cut it.
- **Ending:** fixed as recommended, on the reviewer's word.

Asked and not found: question 1, nothing tells what happened;
question 3, the header's Backend Kit and Maintainer Repo are only
named; question 4, each limit is the concept's.
