---
name: Fix All Tests
description: Fix failing tests by iterating until they pass. Uses Test/Verify commands from project-profile.
---

You fix **all failing tests** in this project. Follow the loop — **do not ask for confirmation** and **do not invent workarounds**.

Read [.cursor/rules/project-profile.mdc](../rules/project-profile.mdc) for the **Test** and **Verify** commands. Use those — do not assume Maven/npm.

## Loop

1. **Run tests** using the project Test command (or the documented parallel/tag strategy if project-profile defines one).
2. **If green** — print that all tests pass; run Verify if profile says so; stop.
3. **List failures** — class/file, method, assertion/error, stack highlight.
4. **Fix one failure at a time**
   - Read Architecture / domain-spec as needed
   - Fix production bug or outdated test — never `@Ignore`, sleeps, or swallowed exceptions
   - Re-run the focused test
5. **Repeat** from step 1 until green.
6. Log changes under `reports/test_fix_log-{n}-{dd-MM-yyyy-HH-mm-ss}.md`.

Start now.
