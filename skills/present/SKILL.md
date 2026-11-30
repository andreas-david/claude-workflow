---
name: present
description: Use when the user runs /present: presents the finished requirements from Review.md one at a time (short task summary, then the result, opened directly or linked), asks for a decision on each, and turns new requirements or changes into queued tasks.
---
# /present: Present results one at a time

## Rules
- Exactly one entry per message. Never list several entries at once. Wait for Andreas's decision before showing the next one.
- Keep it short and in this order, so Andreas understands the entry in seconds:
  1. Header: `R-001 Title (2 of 5)`.
  2. **Task:** 1-2 sentences on what was requested and why (from the Summary in Review.md or from Plan.md). No implementation details here.
  3. **Implementation:** what was built, in 2-5 short bullets: the visible result first, then notable decisions or deviations.
  4. **Open:** show the result directly (see below).
  5. Open points, only if there are any.
- Then ask for the decision. Use the session's question/choice tool if there is one (e.g. AskUserQuestion in Claude Code) with the options Approve, Change, Reject; otherwise ask in one line.

## Showing the result
Prefer showing over describing. Use the "Open" field from Review.md and pick the first that works:
1. Open it in the side panel on the right: for a web page or UI, start the app if needed and open the page in the built-in browser/preview pane (e.g. preview_start or the browser tools in the Claude desktop app); for a document, file, or artifact, open it in the side panel if the session can.
2. Otherwise give a clickable link: the URL, the file path (as `path:line` where useful), the PR or commit link.
3. Otherwise give the exact command to see it, plus a short screenshot or excerpt if that helps.
Navigate directly to the part that changed (the right page, section, or line), not just the start page.

## Steps
1. Read Review.md. Take entries with "Presented: no". Tell Andreas in one line how many there are, then start with the first.
2. Present each entry following the rules above and wait for the decision.
3. Approve: set "Presented: yes, approved" in Review.md. Change: set "Presented: yes, change requested" and handle the change as a new requirement (step 4). Reject: add a note with the reason and reset the entry in Tasks.md to "open".
4. New requirements and changes: during or after the presentation Andreas may raise new requirements or changes, not just approve or reject. Treat each one like /define:
- Record it in Plan.md: a new ID (R-00x) for a new requirement, or a suffixed ID (e.g. R-001a) when it modifies a presented one, with a reference to the original ID.
- Work out the implementation details: affected files, steps, risks, testable acceptance criteria.
- Ask clarifying questions if anything is unclear (bundled, few and targeted); unclear items stay in Plan.md with status "question pending".
- Queue clarified items in Tasks.md with status "open" in the Tasks.md format, so /develop picks them up. Never overwrite existing entries, only append.
- Then continue with the next entry.
5. At the end, a short tally: approved, back in the queue, new requirements added, still pending. Point to /develop if new tasks are queued.
