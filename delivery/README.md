# Delivery — how its parts land in a CBC Run

A Local Map (ADR-0045): how the parts of `delivery/` relate, and
where each lands in a CBC Run. What each part is, is
`ARCHITECTURE.md`'s (`ARCHITECTURE.md` §2, *The delivery and the CBC Runs*). How a CBC
Run is born is `delivery/installs/pure-seed.md`. How it is updated
afterwards, and how what it learns comes back, is Change, in keeping
knowledge, `knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md`.

## 1. The groups and the tree

Which file lands where, and its kind, is `knowledge/adapted-cases/cbc-backend-design/kit-files.md`'s, file by file. This map is a summary of it: why the tree lands as it does, group by group.

`container/`, `method/` and `spring-postgres/` are each laid out as
the part of the CBC Run's tree they land as: inside `delivery/<group>/`,
every path is the path it lands at. So
`delivery/method/docs/glossary/method.md` lands at
`docs/glossary/method.md`, and the three copied on top of one
another *are* the CBC Run's tree. No mapping, and nothing to forget. A
group is left out by not naming its directory (ADR-0029, ADR-0036).

The method's two Agent Skills, cbc-framing and cbc-slice, and the
stack's three, cbc-bootstrap, infra-establish and infra-serve, are kept
in the layers instead, at
`knowledge/adapted-cases/cbc-backend-design/cbc-system-design/<name>/`.
The birth copies each to `.claude/skills/<name>/`, and its
understanding text to `.claude/understanding/<name>.md`; the stack's
three only for a CBC Run on Spring and PostgreSQL
(`delivery/installs/pure-seed.md`).

The Backend Kit's 4 Output Shapes are kept in the layers too, at
`knowledge/adapted-cases/cbc-backend-design/cbc-system-design/output-shapes/`,
and the birth copies them to `.claude/shapes/`. The Agent Rule for
them, shapes-lifecycle, is kept with its understanding text at
`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/shapes-lifecycle/`,
and lands at `.claude/rules/shapes-lifecycle.md`, its understanding
text at `.claude/understanding/shapes-lifecycle.md`. An Output Shape
travels with the part of the Backend Kit whose output it shapes; the
rest is in Output Shapes, in CBC backend design (`knowledge/problem-domain-ideas/cbc-backend-design/output-shapes-in-cbc-backend-design.md` §3, *Output Shapes from the Backend Kit*).

The Backend Kit's one-home and writing Agent Rules are kept in the
layers too, each with its understanding text, at
`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/<name>/`.
The birth copies each `rule.md` to `.claude/rules/<name>.md`, and its
understanding text to `.claude/understanding/<name>.md`.

The Backend Kit's two Agent Skills for looking back, retrospective and
apply-retrospective, and its visual-comparison, commit-plan and commit-messages Agent Skills are kept in the layers too, each with its
understanding text, at
`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/<name>/`.
The birth copies each to `.claude/skills/<name>/`, and its
understanding text to `.claude/understanding/<name>.md`.

Change's two Adapted Cases for a Backend Repo, change-a-kit-copy and
take-the-kit-update, are kept in the layers too, each with its
understanding text, at
`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/<name>/`.
The birth copies change-a-kit-copy's `rule.md` to
`.claude/rules/change-a-kit-copy.md`, take-the-kit-update to
`.claude/skills/take-the-kit-update/`, and each understanding text to
`.claude/understanding/<name>.md`. The Backend Kit's Defined Terms,
`knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md`,
land at `.claude/defined-terms.md`.

The method's own files, such as `docs/system/`, which the
cbc-framing Agent Skill writes, sit beside the records in the CBC Run,
not in place of them. Events of the method are recorded where the
container's records table and each Record Stub's header comment say.

## 2. Three ways a file lands

### 2.1 Own from birth

The container's two Record Stubs, the plan's and the glossary's; the
Backend Kit's other Record Stubs, its Entry File, its Decisions Log's
Record Stub, its scratch space's README and the Hygiene Base, are
copied once and are the CBC Run's from then on.
They are never delivered again
(`docs/conventions/exchange/` §2.4, *The records' exception*, in git at `cd521300`).

### 2.2 Pinned copies

- the Container Group's Approach on Trial;
- the five Agent Skills of the Backend Kit's CBC system design, and
  its 4 Output Shapes, with the shapes-lifecycle Agent Rule;
- the Backend Kit's two Agent Skills for looking back, and its
  visual-comparison, commit-plan and commit-messages Agent Skills;
- the Backend Kit's one-home and writing Agent Rules;
- Change's two Adapted Cases for a Backend Repo, and the Backend
  Kit's Defined Terms;
- each group's delivered Glossary Names, in `docs/glossary/`;
- the concept (§3, *The one exception*).

(`docs/conventions/exchange/` §3.2, *What goes* and §3.3, *A group's place in the tree*, in git at `cd521300`). They land where the container
claims nothing. A Backend Repo changes one as the change-a-kit-copy
Agent Rule says, and takes a newer one by a Kit Update
(`knowledge/problem-domain-ideas/keeping-knowledge/change-in-keeping-knowledge.md`
§3.1, *Change a Kit Copy*, and §3.6, *Take the Kit Update*).

An Agent Skill's Agent Skill Templates are delivered with the Agent Skill as pinned copies. How
a CBC Run fills an Agent Skill Template, and what it does when it deviates
from one, is said where each is used, in its Agent Skill's walkthrough;
why, in infra-establish's understanding text
(`knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-establish/understanding.md` §3, *Why files to copy*).

### 2.3 Delivery Fills

Text the Pure Seed writes into a file the container already put
there, which is the CBC Run's own from that moment. One exists:

| From here | Into the CBC Run |
|---|---|
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/plan/playbook.md` | its Plan Steps replace everything between the PLAN Record Stub's STEPS markers. The "Steps from:" line names it at the Delivery Pin (`delivery/installs/pure-seed.md` step 4). The CBC Run holds no copy of the playbook. |

## 3. The one exception

| From here | Into the CBC Run |
|---|---|
| `concept/` | `docs/concept/`, read `docs/concept/00-cbc.md` first |

Here the concept is the repo's subject, so it sits at the root. In a
CBC Run it is a pinned reference beside the CBC Run's own work
(`docs/conventions/exchange/` §3.3, *A group's place in the tree*, in git at `cd521300`).

## 4. What the tree does not show

| What | Why |
|---|---|
| `CLAUDE.md` is at `.claude/CLAUDE.md`, not at the root | a CBC Run builds an app, and the root is the app's |
| `.claude/CLAUDE.md` and `README.md` carry bodies composed here, not Record Stubs | they hold two stances a CBC Run can only receive: the paragraph that forbids method work before CBC Framing, and the line that says the concept is a pinned copy. Nothing before the CBC Run Briefing produces them (ADR-0019). Each is a whole file, copied, never merged (ADR-0015). |
| `.claude/kit-version.md` is written, not copied | it names the Kit Version every Kit Copy stands at, and lists the path of each Kit Copy: the birth writes it, and each Update Take rewrites it (take-the-kit-update's item 4) |

In the two composed files, the title line, the records table
and the header comments are the Record Stubs' own form.

## 5. What a CBC Run does not get

Its own decisions, its own `temp/RUN-n.md` files that brief the next CBC Run, and its own versioning: they
are the CBC Run's to make. Nor the agent definitions of the archive
repo the concept came from, since the Agent Skills carry the method
whole (ADR-0006). A CBC Run on another stack
also takes no `spring-postgres/` (`docs/conventions/exchange/` §3.4, *One group per file*, in git at `cd521300`).

## 6. When it lands

Everything copies at birth, including the Agent Skills for phases
that run much later. The Stage 0 of the cbc-slice Agent Skill and of the stack's three Agent Skills refuses to start
before its inputs exist, so an early copy is inert. And one moment
keeps the whole set at one Kit Version. The CBC Run's Plan Steps,
and which Agent Skill each opens, come from the playbook,
`knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/plan/playbook.md`. Only the infra-serve Agent Skill, for an Infrastructure Service Re-entry,
arrives unplanned, and its own trigger covers that.
