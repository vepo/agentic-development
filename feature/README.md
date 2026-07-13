# Feature change requests

One markdown file per **high-level capability**: `feature/<feature-slug>.md` (kebab-case).

**Mandatory process:** [.cursor/rules/development-process.mdc](../.cursor/rules/development-process.mdc).  
**ADRs:** [docs/adr/](../docs/adr/). Template: [docs/adr/template.md](../docs/adr/template.md).

**Manual acceptance:** ADR `Accepted`, task approval (phase 4), and review approval (squad mode) require explicit human messages.

## Resolving `<feature-slug>`

See [change-request-analysis.mdc](../.cursor/rules/change-request-analysis.mdc). Prefer capability names over task names.

## Template

Copy into `feature/<feature-slug>.md`:

```markdown
# <Human-readable feature name>

**Feature version:** 1  
**Status:** planned

## Summary

…

## Wireframe

… | N/A

## Impact

| Area | Notes |
|------|-------|
| Domain / contexts | |
| API / UI | |
| Schema | |
| Tests | |
| Docs | |

### Risks

…

### Feature questions (FQ*n*)

| # | Question | Status | Answer |
|---|----------|--------|--------|
| FQ1 | … | open | |

## Changelog

### <Change name> — YYYY-MM-DD

**Version:** 1  
**Status:** planned

**Description:** …

**Domain model:** N/A | updated YYYY-MM-DD

**Impact on other features:**

| Feature / area | Impact |
|----------------|--------|
| — | None identified |

### Architecture questions (AQ*n*)

| # | Question | Status | Answer |
|---|----------|--------|--------|
| AQ1 | … | open | |

## Architecture

### ADRs

…

### Design

…

#### Feature checklist

| ID | Criterion | Source | Done |
|----|-----------|--------|------|
| FC1 | … | FQ1 | ☐ |
| FCdev | Dev seed / explorability covers happy path (if applicable) | development-experience | ☐ |

#### Tasks

| ID | Task | Depends | Expected outcome | Tests | Done |
|----|------|---------|------------------|-------|------|
| T1 | … | — | … | TC1 | ☐ |

#### Test coverage

| ID | Kind | Test | Covers | Done |
|----|------|------|--------|------|
| TC1 | unit \| integration \| e2e | … | T1 | ☐ |

**Development approval:** _(pending)_

**Implementation notes:** …
```

In **squad** mode, add layer tags on tasks, a **Review findings** table, and **Review approval** before `done`.

## Feature index

| Capability | File | Status |
|------------|------|--------|
| _(add rows as you create feature docs)_ | | |

## Versioning

- **Feature version** — highest changelog Version in the file
- **FQ*n*** / **AQ*n*** — product vs technical questions
- **FC*n***, **T*n***, **TC*n*** — per changelog entry; recheck FC before `done`
