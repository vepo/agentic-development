# Record architecture decisions

> **Status**: Proposed
>
> **Updated**: 2026-07-10
>
> **Acceptance / reopen:** human only. See [.cursor/rules/development-process.mdc](../../.cursor/rules/development-process.mdc).

## Summary

We will record transversal technical decisions as Architecture Decision Records (ADRs) under `docs/adr/`, using a shared template, changelog, and manual acceptance workflow.

## Drivers

* Agents and humans need a durable place for stack and cross-cutting choices.
* Feature docs alone are not enough for decisions that outlive one change request.
* Acceptance must stay with humans so agents cannot silently lock the architecture.

## Options

### A — ADRs in `docs/adr/`

Numbered markdown files with status, drivers, options, recommendation, and changelog.

### B — Wiki / external tool only

Decisions live outside the repo.

### C — Inline in ARCHITECTURE.md only

Single living document without per-decision lifecycle.

## Options Analysis

### A

* Pro: versioned with code; reviewable in PRs; fits agentic process
* Con: requires discipline to keep index updated

### B

* Pro: rich tooling
* Con: easy to drift from the codebase; weaker agent access

### C

* Pro: simple
* Con: poor history; hard to supersede or reopen a single decision

## Recommendation

Adopt **option A**. Use [template.md](template.md). Agents create ADRs as `Proposed`; humans accept.

### Consequences

* Pro: clear baseline for `/startup` and later features
* Con: team must learn the accept/reopen phrases

### Confirmation

`docs/adr/README.md` lists ADRs; feature **Architecture** sections link relevant Accepted ADRs.

## Changelog

| Date | Event | Detail |
|------|-------|--------|
| 2026-07-10 | proposed | Baseline ADR for agentic-development reference. |

## More Information

- [.cursor/rules/adr.mdc](../../.cursor/rules/adr.mdc)
- Process: [.cursor/rules/development-process.mdc](../../.cursor/rules/development-process.mdc)
