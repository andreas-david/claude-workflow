---
name: present
description: Use when the user runs /present: presents the finished requirements from Review.md one by one, records approval or change requests, and turns any new requirements or changes raised along the way into queued tasks.
---
# /present: Present results one by one
## Steps
1. Read Review.md. Take entries with "Presented: no".
2. Present them one at a time, one per step, and wait for feedback each time: what was requested (from Plan.md), what was built, how Andreas can check it himself, open points.
3. For each entry ask: approve, change, or reject?
4. Approve: set "Presented: yes, approved" in Review.md. Change: set "Presented: yes, change requested" and handle the change as a new requirement (step 5). Reject: add a note with the reason and reset the entry in Tasks.md to "open".
5. New requirements and changes: during or after the presentation Andreas may raise new requirements or changes, not just approve or reject. Treat each one like /define:
- Record it in Plan.md: a new ID (R-00x) for a new requirement, or a suffixed ID (e.g. R-001a) when it modifies a presented one, with a reference to the original ID.
- Work out the implementation details: affected files, steps, risks, testable acceptance criteria.
- Ask clarifying questions if anything is unclear (bundled, few and targeted); unclear items stay in Plan.md with status "question pending".
- Queue clarified items in Tasks.md with status "open" in the Tasks.md format, so /develop picks them up. Never overwrite existing entries, only append.
6. At the end, a short tally: approved, back in the queue, new requirements added, still pending. Point to /develop if new tasks are queued.
