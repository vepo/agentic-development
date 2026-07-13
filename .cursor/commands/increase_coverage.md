---
name: Increase Code Coverage
description: Raise test coverage toward the project target using meaningful assertions. Prefer deleting proven-dead code.
---

Raise coverage using the project's coverage tool (from [project-profile.mdc](../rules/project-profile.mdc) **Other** commands, or detect JaCoCo/Istanbul/coverage.py).

## Defaults

- Target: **≥80%** instruction **and** branch when measurable; otherwise ask the user for the target.
- Prefer deleting dead code over testing unreachable junk.
- Tests must assert behaviour (domain language).

## Loop

1. Measure coverage.
2. Pick the highest-value gap.
3. Add tests (Red/Green) or remove dead code.
4. Re-measure until target or user stops.
5. Log to `reports/coverage_log-*.md`.
6. End with Verify green.
