# The Backend Kit's files

<!--
What it is: the Maintainer Repo's list of the Backend Kit's files, and the one home of which files those are. Each row names a file, where it lands in a Backend Repo, and its kind. It is never shipped: a Backend Repo's own list is the paths of its Kit Copies, in its .claude/kit-version.md.
What it stands on: knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md §3, The layers, for what the Backend Kit holds.
What stands on it: delivery/installs/pure-seed.md, which writes a Backend Repo's list of Kit Copies from it, its copy lines checked against it; the deliver-the-kit-update Agent Skill, .claude/skills/deliver-the-kit-update/SKILL.md, which compares two Kit Versions by it and takes each Kit Copy to its path; and the birth-a-backend-repo Agent Skill, .claude/skills/birth-a-backend-repo/SKILL.md, which copies each file to its path at birth and checks the delivery against it.
How it is edited: a row changes in the commit that adds, moves or removes its file, or changes where it lands. Its rows are checked against git ls-files of the folders it lists.
-->

Every file the Backend Kit holds is listed here once, with where it lands in a Backend Repo. Each is one of three kinds:

- a Kit Copy lands at birth, and each Kit Update brings it at a newer Kit Version. A Backend Repo changes it only as change-a-kit-copy says;
- a file of the Backend Repo's own lands at birth, and is the Backend Repo's from then on. No Kit Update carries it;
- a file not shipped is kept here, and lands nowhere yet. The three files of the Stack Overlay for Java and Spring wait on `TODO.md`, the item "Decide whether the cbc-bootstrap Agent Skill points at the Spring Stack Overlay, or 'grow, never overwrite' stands".

Borrowed:

| Defined Term | Defined in |
|---|---|
| Adapted Case | `knowledge/backbone-ideas/layers-of-knowledge.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Backend Kit | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Defined Term | `knowledge/backbone-ideas/defined-terms.md` §1, *Its Defined Terms* |
| Kit Copy | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Kit Update | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Kit Version | `knowledge/problem-domain-ideas/keeping-knowledge/change-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Maintainer Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Output Shape | `knowledge/backbone-ideas/output-shapes.md` §1, *Its Defined Terms* |
| Plan Step | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |
| Stack Overlay | `knowledge/backbone-ideas/repo-hygiene.md` §1, *Its Defined Terms* |

## 1. In layer 3

The Backend Kit's Adapted Cases, its Defined Terms and its Output Shapes, kept beside this list.

| File here | Where it lands in a Backend Repo | Kind |
|---|---|---|
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-bootstrap/SKILL.md` | `.claude/skills/cbc-bootstrap/SKILL.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-bootstrap/references/app-structure.md` | `.claude/skills/cbc-bootstrap/references/app-structure.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-bootstrap/references/spring-boot-walkthrough.md` | `.claude/skills/cbc-bootstrap/references/spring-boot-walkthrough.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-bootstrap/references/spring-harness-reference.md` | `.claude/skills/cbc-bootstrap/references/spring-harness-reference.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-bootstrap/references/spring-pom-convention.md` | `.claude/skills/cbc-bootstrap/references/spring-pom-convention.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-bootstrap/templates/application.yaml` | `.claude/skills/cbc-bootstrap/templates/application.yaml` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-bootstrap/templates/readme-run-test.md` | `.claude/skills/cbc-bootstrap/templates/readme-run-test.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-bootstrap/templates/testcontainers.properties` | `.claude/skills/cbc-bootstrap/templates/testcontainers.properties` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/cbc-bootstrap/understanding.md` | `.claude/understanding/cbc-system-design/cbc-bootstrap.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/frame-the-system/SKILL.md` | `.claude/skills/frame-the-system/SKILL.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/frame-the-system/references/frame-the-system-workflow.md` | `.claude/skills/frame-the-system/references/frame-the-system-workflow.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/frame-the-system/references/the-whole-system-in-plain.md` | `.claude/skills/frame-the-system/references/the-whole-system-in-plain.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/frame-the-system/references/worked-example.md` | `.claude/skills/frame-the-system/references/worked-example.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/frame-the-system/understanding.md` | `.claude/understanding/cbc-system-design/frame-the-system.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/build-the-next-slice/SKILL.md` | `.claude/skills/build-the-next-slice/SKILL.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/build-the-next-slice/references/build-the-next-slice-workflow.md` | `.claude/skills/build-the-next-slice/references/build-the-next-slice-workflow.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/build-the-next-slice/references/system-readiness.md` | `.claude/skills/build-the-next-slice/references/system-readiness.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/build-the-next-slice/references/worked-example.md` | `.claude/skills/build-the-next-slice/references/worked-example.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/build-the-next-slice/understanding.md` | `.claude/understanding/cbc-system-design/build-the-next-slice.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-establish/SKILL.md` | `.claude/skills/infra-establish/SKILL.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-establish/references/establishment-walk.md` | `.claude/skills/infra-establish/references/establishment-walk.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-establish/references/postgres-role-split.md` | `.claude/skills/infra-establish/references/postgres-role-split.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-establish/references/postgres-setup-walkthrough.md` | `.claude/skills/infra-establish/references/postgres-setup-walkthrough.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-establish/templates/.env.example` | `.claude/skills/infra-establish/templates/.env.example` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-establish/templates/bootstrap.sql` | `.claude/skills/infra-establish/templates/bootstrap.sql` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-establish/templates/compose.yaml` | `.claude/skills/infra-establish/templates/compose.yaml` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-establish/templates/flyway.conf` | `.claude/skills/infra-establish/templates/flyway.conf` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-establish/templates/readme-prerequisites.md` | `.claude/skills/infra-establish/templates/readme-prerequisites.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-establish/templates/verify-database-model.sql` | `.claude/skills/infra-establish/templates/verify-database-model.sql` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-establish/understanding.md` | `.claude/understanding/cbc-system-design/infra-establish.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-serve/SKILL.md` | `.claude/skills/infra-serve/SKILL.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/infra-serve/understanding.md` | `.claude/understanding/cbc-system-design/infra-serve.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/output-shapes/evidence-test.md` | `.claude/shapes/evidence-test.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/output-shapes/kill.md` | `.claude/shapes/kill.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/output-shapes/registry-entry.md` | `.claude/shapes/registry-entry.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/cbc-system-design/output-shapes/slice-record.md` | `.claude/shapes/slice-record.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/defined-terms/defined-terms.md` | `.claude/defined-terms.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/looking-back/apply-retrospective/SKILL.md` | `.claude/skills/apply-retrospective/SKILL.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/looking-back/apply-retrospective/understanding.md` | `.claude/understanding/looking-back/apply-retrospective.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/records/architecture/ARCHITECTURE.md` | `ARCHITECTURE.md` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/records/backlog/TODO.md` | `TODO.md` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/change-knowledge/change-a-kit-copy/rule.md` | `.claude/rules/change-a-kit-copy.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/change-knowledge/change-a-kit-copy/understanding.md` | `.claude/understanding/change-knowledge/change-a-kit-copy.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/records/changelog/CHANGELOG.md` | `CHANGELOG.md` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/tool-binding/claude-code-tool-binding/understanding.md` | `.claude/understanding/tool-binding/claude-code-tool-binding.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/commit-messages/SKILL.md` | `.claude/skills/commit-messages/SKILL.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/commit-messages/understanding.md` | `.claude/understanding/ways-of-working/commit-messages.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/commit-plan/SKILL.md` | `.claude/skills/commit-plan/SKILL.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/commit-plan/understanding.md` | `.claude/understanding/ways-of-working/commit-plan.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/change-knowledge/cover-new-work/SKILL.md` | `.claude/skills/cover-new-work/SKILL.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/change-knowledge/cover-new-work/understanding.md` | `.claude/understanding/change-knowledge/cover-new-work.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/agent-files/decisions-log/decisions.md` | `.claude/decisions.md` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/records/decisions/0001-record-architecture-decisions.md` | `docs/adr/0001-record-architecture-decisions.md` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/records/devlog/devlog.md` | `devlog/devlog.md` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/agent-files/entry-file/CLAUDE.md` | `.claude/CLAUDE.md` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/one-home/rule.md` | `.claude/rules/one-home.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/one-home/understanding.md` | `.claude/understanding/ways-of-working/one-home.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/own-defined-terms/defined-terms.md` | `docs/defined-terms.md` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/records/plan/PLAN.md` | `PLAN.md` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/records/plan/playbook.md` | its Plan Steps, filled into `PLAN.md` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/records/readme/README.md` | `README.md` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/repo-hygiene/.editorconfig` | `.editorconfig` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/repo-hygiene/.gitattributes` | `.gitattributes` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/repo-hygiene/.gitignore` | `.gitignore` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/repo-hygiene/java-spring/editorconfig.part` | — | not shipped |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/repo-hygiene/java-spring/gitattributes.part` | — | not shipped |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/repo-hygiene/java-spring/gitignore.part` | — | not shipped |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/repo-hygiene/understanding.md` | `.claude/understanding/ways-of-working/repo-hygiene.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/looking-back/retrospective/SKILL.md` | `.claude/skills/retrospective/SKILL.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/looking-back/retrospective/understanding.md` | `.claude/understanding/looking-back/retrospective.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/records/scratch-space/README.md` | `temp/README.md` | the Backend Repo's own |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/shapes-lifecycle/rule.md` | `.claude/rules/shapes-lifecycle.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/shapes-lifecycle/understanding.md` | `.claude/understanding/ways-of-working/shapes-lifecycle.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/change-knowledge/take-the-kit-update/SKILL.md` | `.claude/skills/take-the-kit-update/SKILL.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/change-knowledge/take-the-kit-update/understanding.md` | `.claude/understanding/change-knowledge/take-the-kit-update.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/visual-comparison/SKILL.md` | `.claude/skills/visual-comparison/SKILL.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/visual-comparison/understanding.md` | `.claude/understanding/ways-of-working/visual-comparison.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/writing/rule.md` | `.claude/rules/writing.md` | Kit Copy |
| `knowledge/adapted-cases/cbc-backend-design/keeping-knowledge/ways-of-working/writing/understanding.md` | `.claude/understanding/ways-of-working/writing.md` | Kit Copy |

## 2. Still shipped from elsewhere

Files that still wait for their move into layer 3. Each move changes its row in the same commit.

| File here | Where it lands in a Backend Repo | Kind |
|---|---|---|
| `concept/00-cbc.md` | `docs/concept/00-cbc.md` | Kit Copy |
| `concept/01-layered-system.md` | `docs/concept/01-layered-system.md` | Kit Copy |
| `concept/02-guarantees-and-walls.md` | `docs/concept/02-guarantees-and-walls.md` | Kit Copy |
| `concept/03-cbc-framing.md` | `docs/concept/03-cbc-framing.md` | Kit Copy |
| `concept/04-cbc-slice.md` | `docs/concept/04-cbc-slice.md` | Kit Copy |
