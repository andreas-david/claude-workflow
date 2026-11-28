---
name: develop
description: Use when the user runs /develop: picks a sensible order for the open requirements in Tasks.md to avoid rework, works through them on its own, verifies them, and logs each finished one in Review.md.
---
# /develop: Work through requirements autonomously
## Steps
1. Read Tasks.md and Plan.md. Collect all entries with status "open".
2. Choose the execution order yourself, not file order, to avoid rework later:
- Dependencies and shared foundations first (data model, shared modules, config).
- Entries that touch the same files are grouped together.
- Risky or architecture-shaping entries early, so their outcome can shape the rest.
- Small independent entries last.
Write the chosen order at the top of Tasks.md in an "Execution order" section, one line per entry with a short reason, e.g.:
## Execution order
1. R-003 Data model: foundation for R-001 and R-004
2. R-001 Login: depends on R-003, same files as R-004
3. R-004 Profile page: same files as R-001
4. R-002 Typo fix: small and independent
After each entry, re-evaluate the remaining order if findings change the picture, and update the section with the reason.
3. Work through the entries in that order. For each entry:
- Set status to "in progress".
- Implement following the steps in the entry; decide small deviations yourself and note them.
- Verify: run tests/build, check off each acceptance criterion.
- In a Git repo: one commit per requirement on a shared branch, commit message with the ID (e.g. "R-001: Title").
- Set status to "done" and append an entry to Review.md:
## R-001 Title
Result: what was built
Changed files: ...
Verification: what was tested and how, result
Open points: ...
Presented: no
4. If a blocker or a question comes up that only Andreas can answer: set the entry to "waiting for Andreas", note the reason, and continue with the next entry. Do not stop.
5. Record failed checks honestly; never report them as done.
6. At the end, a short summary: done, waiting, failed. Point to /present.
