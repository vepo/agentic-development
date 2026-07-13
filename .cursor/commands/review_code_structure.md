---
name: Review Code Structure
description: Read-only architecture audit — layers, boundaries, duplication. Writes a report under reports/.
---

Perform a **read-only** structure review.

## Focus

- Layering / module boundaries from ARCHITECTURE and project-profile
- Domain language vs generic naming
- Duplication and bypass of public APIs
- Test placement and missing critical coverage
- Concerns listed under project-profile **Main concerns**

## Output

Write `reports/code-structure-review-{dd-MM-yyyy-HH-mm-ss}.md` with findings (`blocker` | `suggestion`). **Do not change code** unless the user asks in a follow-up.
