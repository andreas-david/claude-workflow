---
name: present
description: Use when the user runs /present: presents the finished requirements from Review.md one at a time, with a short explanation of the task in the chat and the material that shows the solution opened in the side panel on the right, asks for a decision on each, and turns new requirements or changes into queued tasks.
---
# /present: Present results one at a time

## Rules
- Exactly one entry per message. Never list several entries at once. Wait for Andreas's decision before showing the next one.
- Every entry MUST be presented with material in the side panel on the right (see below). Presenting an entry only as text in the chat is not allowed. No entry is skipped.
- In the chat, keep it short and in this order:
  1. Header: `R-001 Title (2 of 5)`.
  2. **Task:** 1-2 sentences on what was requested and why (from the Summary in Review.md or from Plan.md).
  3. **Solution:** 2-4 short bullets on how it was solved, pointing to what is visible on the right.
  4. Open points, only if there are any.
- Then ask for the decision. Use the session's question/choice tool if there is one (e.g. AskUserQuestion in Claude Code) with the options Approve, Change, Reject; otherwise ask in one line.

## Material in the side panel (required)
Open the material at the same time as the chat message, so Andreas sees on the right how the task was solved: images, texts, a prototype, or the web page itself.
1. Get the material from the "Material" field in Review.md and from `presentation/R-001/`.
2. If it is missing or not meaningful, create it now before presenting, the same way /develop would: start the app and take screenshots, render the text or document, build a prototype, or write a short HTML page `presentation/R-001/index.html` with what changed, key excerpts, and test results. Record it in the Material field.
3. Open it in the side panel on the right, using what the session offers:
   - Web page, UI, or prototype: start the app or a local server if needed and open the page in the built-in browser or preview pane (e.g. preview_start or the browser tools in the Claude desktop app). Navigate directly to the changed part.
   - Images, texts, documents, or several pieces: open `presentation/R-001/index.html` (or the single file) in the preview pane, or publish it as an artifact and open that in the side panel.
4. Only if the session truly cannot open anything on the right: give a clickable link to the material (URL or file path) in the first line of the message and say why it could not be opened. The material itself must still exist.

## Steps
1. Read Review.md. Take entries with "Presented: no". Tell Andreas in one line how many there are, then start with the first.
2. Present each entry following the rules above (material on the right, short text in the chat) and wait for the decision.
3. Approve: set "Presented: yes, approved" in Review.md. Change: set "Presented: yes, change requested" and handle the change as a new requirement (step 4). Reject: add a note with the reason and reset the entry in Tasks.md to "open".
4. New requirements and changes: during or after the presentation Andreas may raise new requirements or changes, not just approve or reject. Treat each one like /define:
- Record it in Plan.md: a new ID (R-00x) for a new requirement, or a suffixed ID (e.g. R-001a) when it modifies a presented one, with a reference to the original ID.
- Work out the implementation details: affected files, steps, risks, testable acceptance criteria.
- Ask clarifying questions if anything is unclear (bundled, few and targeted); unclear items stay in Plan.md with status "question pending".
- Queue clarified items in Tasks.md with status "open" in the Tasks.md format, so /develop picks them up. Never overwrite existing entries, only append.
- Then continue with the next entry.
5. At the end, a short tally: approved, back in the queue, new requirements added, still pending. Point to /develop if new tasks are queued.
