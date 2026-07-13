---
name: startup
description: Bootstrap or refresh Cursor agent infrastructure for this project. Detect architecture, ask about concerns and common commands, then update rules, AGENTS.md, and related files. Use when enabling agentic development, onboarding a repo, or after major stack changes.
---

# Startup — configure agentic development

You are bootstrapping **agentic development** for the current workspace using the portable process in `.cursor/rules/development-process.mdc`.

**Goal:** identify architecture, learn the user's concerns and common commands, then **write/update** Cursor infrastructure so later agents follow this project's reality.

Do **not** implement product features in this command. Only configure docs/rules/agents/commands.

---

## Phase A — Discover (read-only)

Scan the repository root and key configs. Prefer evidence over assumptions.

### A1. Identity and VCS

- Project name: folder name, `name` in `package.json` / `pom.xml` / other manifests
- Existing `AGENTS.md`, `.cursor/`, `ARCHITECTURE.md`, `feature/`, `docs/`

### A2. Architecture signals

Detect what exists (note paths and versions when obvious):

| Signal | Look for |
|--------|----------|
| Languages | `*.java`, `*.ts`/`*.tsx`, `*.py`, `*.go`, `*.rs`, `*.kt`, … |
| JVM | `pom.xml`, `build.gradle*`, `mvnw`, Quarkus/Spring deps |
| Node | `package.json`, lockfiles, Next/Angular/React/Vue |
| Python | `pyproject.toml`, `requirements.txt`, `manage.py` |
| Go / Rust | `go.mod`, `Cargo.toml` |
| Containers | `Dockerfile*`, `compose*.yml` |
| CI | `.github/workflows/*`, other CI configs |
| DB / migrations | Flyway/Liquibase/Prisma/Alembic/SQL folders |
| Monorepo | `apps/`, `packages/`, workspaces |
| Tests | Surefire, Jest, Vitest, pytest, go test, Playwright, … |

### A3. Existing agentic setup

If `.cursor/rules/project-profile.mdc` already has real values (not `{{…}}` placeholders), treat this as a **refresh**: preserve user customizations unless the user asks to overwrite.

Summarize findings in a short **Architecture draft** (bullet list) before asking questions.

---

## Phase B — Ask the user

Ask in a structured way (batch questions; use AskQuestion when available). Do not proceed to write files until answers are sufficient.

### B1. Process mode

1. **compact** (5 phases: analysis → architecture → tasks → approval → TDD → done) — planning in the main agent; lighter roster  
2. **squad** (7 phases: + domain agent, role developers, readonly review, human review approval) — fuller Contraponto-style pipeline  

Recommend based on team size / complexity, but **let the user choose**.

### B2. Main concerns

Ask which concerns matter most (multi-select). Examples:

- Domain / ubiquitous language rigor  
- ADR discipline and manual acceptance  
- TDD as mandatory for behaviour changes  
- Code review gate before `done` (implies **squad** or a review command habit)  
- API / contract compliance  
- UI / UX consistency  
- Dev seed / local explorability for every feature  
- Security / auth boundaries  
- Performance / observability  
- Docs sync (README, catalog, ARCHITECTURE)  
- Other (free text)

Record priorities; they become the **Main concerns** section in `project-profile.mdc` and drive which optional agents/rules to emphasize.

### B3. Common commands

Ask for the commands the team actually uses (accept "detect and propose" then confirm):

| Action | Ask for |
|--------|---------|
| **Verify** | Full CI-like check before `done` (e.g. `mvn verify`, `npm test && npm run build`) |
| **Test** | Fast / focused test command |
| **Lint / format** | Formatter or linter |
| **Run locally** | Dev server / `quarkus:dev` / `docker compose up` |
| **Other** | Coverage, codegen, e2e, etc. |

If the user is unsure, propose from Phase A detection and ask for confirmation.

### B4. Source roots and seed

Confirm production, test, and UI roots. Ask whether a **dev seed** file/script exists (path) or should be omitted.

### B5. Optional stack rules

Ask whether to **stub** project-specific rules now (e.g. `<project>-java.mdc`, `<project>-frontend.mdc`) with TODOs for the team to fill, or only write the portable process + profile.

---

## Phase C — Update Cursor infrastructure

Apply changes in the **current project** (the workspace being configured — not only this reference repo).

### C1. Write `.cursor/rules/project-profile.mdc`

Replace placeholders with real values: identity, process mode, stack summary, concerns list, commands table, source roots, testing notes, stack rules list.

Set `alwaysApply: true`.

### C2. Align process mode

Ensure [development-process.mdc](../rules/development-process.mdc) remains the source of truth for phases; profile holds the chosen mode. If mode is **squad**, ensure role agents exist under `.cursor/agents/` (copy from this reference if missing):

- `product-owner.md`, `domain-model.md`, `architect.md`, `task-modeller.md`
- layer developer/reviewer stubs as needed (or generic `implementer.md` / `reviewer.md` if layers unknown)
- `tdd-red.md`, `tdd-green.md`, `tdd-refactor.md`, `docs-sync.md`

If mode is **compact**, keep TDD + `domain-model` + `docs-sync`; role agents may remain for optional delegation.

### C3. Update `AGENTS.md`

Fill the template: project name, process mode, doc map (only docs that exist or that you create stubs for), commands table, agents table, finish gate wording.

### C4. Ensure scaffolding exists

Create if missing (do not overwrite rich existing content):

- `feature/README.md` (from reference template)
- `docs/adr/template.md`, `docs/adr/README.md`, `docs/adr/0001-record-architecture-decisions.md`
- `docs/domain-specification.md`, `docs/feature-catalog.md`
- `ARCHITECTURE.md` stub if absent (short: stack + pointer to ADRs)
- `reports/.gitkeep` if useful

### C5. Optional stack rule stubs

If requested, create concise `.cursor/rules/<slug>-*.mdc` files with:

- frontmatter `description` + sensible `globs`
- short "conventions TBD" sections filled with **detected** facts only (no invented style guides)

### C6. Customize maintenance commands

Update `.cursor/commands/fix_tests.md` (and siblings if needed) so example shell commands match the confirmed **Test** / **Verify** commands — remove wrong-stack examples (e.g. Maven-only loops on a pure Node repo).

### C7. Record a short setup note

Append or create `docs/conventions-checklist.md` with a row: agentic startup completed, date, process mode, verify command.

---

## Phase D — Report

Present:

1. Architecture summary (detected)
2. Choices (mode, concerns, commands)
3. Files created or updated (paths)
4. **Next steps for the human:** fill ubiquitous language; accept ADR-0001; add stack conventions; run a dry feature analysis on a small change

Remind: agents still must not auto-accept ADRs or code without explicit task IDs.

---

## Rules of engagement

- Prefer **editing** existing project files over duplicating process rules
- Never delete the user's product ADRs or domain-spec content
- Never invent verify commands that were not detected or confirmed
- If the workspace **is** the `agentic-development` reference itself, only refresh templates/placeholders; say so clearly
