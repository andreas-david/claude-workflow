---
name: develop
description: Use when the user runs /develop: works through open requirements in Tasks.md one after another on its own, verifies them, and logs each finished one in Review.md.
---
# /develop: Work through requirements autonomously
## Steps
1. Read Tasks.md. Take all entries with status "open" in file order (dependencies first).
2. For each entry:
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
3. If a blocker or a question comes up that only Andreas can answer: set the entry to "waiting for Andreas", note the reason, and continue with the next entry. Do not stop.
4. Record failed checks honestly; never report them as done.
5. At the end, a short summary: done, waiting, failed. Point to /present.
