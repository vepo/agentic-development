# Agentic Development — Cursor reference

Portable Cursor infrastructure for **gated agent development**: feature analysis → architecture + ADRs → task break → explicit human approval → TDD → (optional review) → docs sync → done.

Derived from the process used in [contraponto](https://github.com/) and [saude-online](https://github.com/) — the shared core, not product-specific stack rules.

## What you get

| Path | Purpose |
|------|---------|
| `.cursor/rules/` | Always-on process rules (phases, FQ/AQ, ADRs, docs, finish gate) |
| `.cursor/agents/` | Role and TDD subagents |
| `.cursor/commands/` | `startup` plus maintenance loops (tests, coverage, structure) |
| `AGENTS.md` | Agent entrypoint — filled by `startup` |
| `feature/` | Feature changelog template |
| `docs/adr/` | ADR template + baseline “record decisions” ADR |
| `docs/domain-specification.md` | Ubiquitous language stub |
| `docs/feature-catalog.md` | UI/capability index stub |
| `templates/` | Optional stack-rule and agent stubs for `startup` to customize |

## Install into a project

From this repo (or a copy):

```bash
# From your target project root
REF=/path/to/agentic-development

cp -n "$REF/AGENTS.md" .
cp -n "$REF/feature/README.md" feature/README.md 2>/dev/null || mkdir -p feature && cp -n "$REF/feature/README.md" feature/
mkdir -p docs/adr .cursor/{rules,agents,commands} reports
cp -n "$REF/docs/adr/"* docs/adr/
cp -n "$REF/docs/domain-specification.md" docs/
cp -n "$REF/docs/feature-catalog.md" docs/
cp -R "$REF/.cursor/rules/"* .cursor/rules/
cp -R "$REF/.cursor/agents/"* .cursor/agents/
cp -R "$REF/.cursor/commands/"* .cursor/commands/
cp -R "$REF/templates" .   # optional — kept for re-runs of startup
```

Or copy the whole tree and delete what you do not need.

**Do not overwrite** existing `AGENTS.md`, ADRs, or stack rules without reviewing diffs.

## First run — `/startup`

In Cursor, run the **`startup`** command (`.cursor/commands/startup.md`).

It will:

1. **Detect** languages, build tools, test runners, and layout.
2. **Ask** about your main concerns (domain rigor, review gates, seed data, API contracts, …).
3. **Ask** for your common commands (verify, test, lint, run, format).
4. **Write** project-specific Cursor files:
   - `.cursor/rules/project-profile.mdc`
   - finish commands in `static-analysis.mdc`
   - process mode (`compact` 5-phase vs `squad` 7-phase) in `development-process.mdc`
   - `AGENTS.md` doc map and command table
   - optional stack rule stubs under `.cursor/rules/`

Re-run `/startup` when the stack or team concerns change.

## Process modes

| Mode | Phases | Best when |
|------|--------|-----------|
| **compact** | 1→2→3→4→5→done | Smaller teams; main agent does planning |
| **squad** | 1→1b→2→3→4→5→6→7→done | Dedicated PO / architect / layer developers / reviewers |

Both modes share: **FQ/AQ**, impact review, **manual ADR acceptance**, **explicit task IDs before code**, working-code invariant, docs + seed finish gates.

## Manual acceptance (non-negotiable)

Agents **never**:

- mark an ADR `Accepted` / `Reopened` without an explicit user message
- start coding because the user answered FQ/AQ or said “implement it”
- mark a feature `done` without the finish gate (and review approval in **squad** mode)

Counts as task approval: `"Approve T1–T5"`, `"Go ahead with T1, T3"`.

## After startup

1. Fill `docs/domain-specification.md` (Ubiquitous Language).
2. Accept or edit baseline ADRs under `docs/adr/`.
3. Add stack conventions as `.cursor/rules/<project>-*.mdc` (startup may stub these).
4. Use `/fix_tests`, `/increase_coverage`, `/review_code_structure` as needed.

## Layout reference

```
your-project/
├── AGENTS.md
├── ARCHITECTURE.md          # you own this
├── feature/
│   └── README.md
├── docs/
│   ├── adr/
│   ├── domain-specification.md
│   └── feature-catalog.md
└── .cursor/
    ├── rules/               # process + project-profile + stack
    ├── agents/
    └── commands/
        └── startup.md
```
