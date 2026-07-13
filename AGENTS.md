# Agent instructions ({{PROJECT_NAME}})

> Generated / updated by `/startup`. Replace placeholders and keep this file accurate.

Read these before changing code or tests:

| Document | Purpose |
|----------|---------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Stack, packages, patterns, system map |
| [docs/adr/](docs/adr/) | Architecture Decision Records |
| [docs/domain-specification.md](docs/domain-specification.md) | Ubiquitous language, bounded contexts, invariants |
| [docs/feature-catalog.md](docs/feature-catalog.md) | Capability / UI route index |
| [feature/](feature/) | Feature analysis, tasks, approval — [feature/README.md](feature/README.md) |
| [.cursor/rules/](.cursor/rules/) | Process + project profile + stack rules |
| [.cursor/agents/](.cursor/agents/) | Role and TDD subagents |

**Process mode:** `{{PROCESS_MODE}}` — see [development-process.mdc](.cursor/rules/development-process.mdc).

**Manual acceptance only:** ADRs → explicit user message; tasks → explicit task IDs (phase 4){{REVIEW_APPROVAL_NOTE}}. Agents must not auto-accept ADRs, approve tasks, or mark `done`.

## Agents vs commands

| Surface | Location | Purpose |
|---------|----------|---------|
| **Agents** | `.cursor/agents/*.md` | Planning, TDD, docs{{SQUAD_NOTE}} |
| **Commands** | `.cursor/commands/*.md` | startup, fix tests, coverage, structure review |

## Rules — four pillars (always on)

| Pillar | Rule | Covers |
|--------|------|--------|
| 1. Building the model | [domain-model.mdc](.cursor/rules/domain-model.mdc) | Domain spec, ubiquitous language, pre-change gate |
| 2. Testing | [project-profile.mdc](.cursor/rules/project-profile.mdc) § Testing | Tiered test commands |
| 3. Coding quality | [static-analysis.mdc](.cursor/rules/static-analysis.mdc) | Finish gate |
| 4. Platform usage | [project-profile.mdc](.cursor/rules/project-profile.mdc) § Stack | Languages, frameworks, layout |

**Process (always on):** [development-process.mdc](.cursor/rules/development-process.mdc), [change-request-analysis.mdc](.cursor/rules/change-request-analysis.mdc), [architecture-design.mdc](.cursor/rules/architecture-design.mdc), [adr.mdc](.cursor/rules/adr.mdc), [development-experience.mdc](.cursor/rules/development-experience.mdc), [feature-catalog.mdc](.cursor/rules/feature-catalog.mdc), [readme.mdc](.cursor/rules/readme.mdc).

## Common commands

| Action | Command |
|--------|---------|
| Verify (finish gate) | `{{VERIFY_CMD}}` |
| Unit / focused tests | `{{TEST_CMD}}` |
| Lint / format | `{{LINT_CMD}}` |
| Run locally | `{{RUN_CMD}}` |

## Project agents

{{AGENTS_TABLE}}

## Commands

| Command | Purpose |
|---------|---------|
| [startup.md](.cursor/commands/startup.md) | Detect architecture; ask concerns & commands; update Cursor infra |
| [fix_tests.md](.cursor/commands/fix_tests.md) | Loop until tests pass |
| [fix_sonar_issues.md](.cursor/commands/fix_sonar_issues.md) | Local static analysis fixes |
| [increase_coverage.md](.cursor/commands/increase_coverage.md) | Coverage loop |
| [review_code_structure.md](.cursor/commands/review_code_structure.md) | Architecture audit → `reports/` |

## Finish gate

Before `done`: approved tasks complete; Feature checklist rechecked; `{{VERIFY_CMD}}` green; docs/seed updated per project profile;{{REVIEW_FINISH_NOTE}} no new linter errors on touched paths.
