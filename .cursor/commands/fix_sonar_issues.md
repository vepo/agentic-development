---
name: Fix Sonar Issues
description: Local static analysis loop — format, compile warnings, IDE diagnostics. No cloud Sonar token required.
---

You improve **local** static quality. Read [project-profile.mdc](../rules/project-profile.mdc) and [static-analysis.mdc](../rules/static-analysis.mdc).

## Loop

1. Run **Lint / format** and **Verify** (or compile) from project-profile.
2. Run IDE diagnostics on recently changed paths (`ReadLints`).
3. Fix issues you introduced or clear, safe debt — **preserve behaviour**.
4. Re-run until clean enough to finish; log to `reports/sonar_fix_log-*.md`.

Do **not** require SonarCloud tokens. Do not ask for confirmation before each fix.
