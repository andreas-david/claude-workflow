---
name: present
description: Use when the user runs /present: presents the finished requirements from Review.md one at a time, with a short explanation of the task in the chat and the material that shows the solution opened in the side panel on the right, asks for a structured decision on each (approved, or rejected with reason/correction), and turns new requirements or changes into queued tasks.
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
- Then ask for the decision as a real user input, never as a free question at the end of the text:
  - Use the session's structured question tool (e.g. AskUserQuestion in Claude Code, a decision card in a project thread). Only if there is none, ask with exactly these two numbered options and wait.
  - Question: `R-001 Title: approved?`
  - Exactly two options:
    1. **Approved** (abgenommen): the result is accepted as it is.
    2. **Rejected with reason/correction** (abgelehnt mit Begründung/Korrektur): Andreas enters what is wrong and what should be different (via the tool's free-text/"Other" field, or in the next message).
  - If Andreas chooses rejection without giving a reason, ask once for the reason/correction before moving on. Do not continue to the next entry without a decision.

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
3. Record the decision:
- Approved: set "Presented: yes, approved" in Review.md and the entry in Tasks.md to "done" (if not already).
- Rejected with reason/correction: set "Presented: yes, rejected" in Review.md and add "Rejection: <reason/correction in Andreas's words>". Then turn the correction into a follow-up requirement with a suffixed ID (e.g. R-001a) as in step 4, referencing the original ID and quoting the reason, and queue it in Tasks.md with status "open" so /develop picks it up. If the correction is unclear, ask before queuing; until then it stays in Plan.md with status "question pending".
4. New requirements and changes: during or after the presentation Andreas may raise new requirements or changes, not just approve or reject. Treat each one like /define:
- Record it in Plan.md: a new ID (R-00x) for a new requirement, or a suffixed ID (e.g. R-001a) when it modifies a presented one, with a reference to the original ID.
- Work out the implementation details: affected files, steps, risks, testable acceptance criteria.
- Ask clarifying questions if anything is unclear (bundled, few and targeted); unclear items stay in Plan.md with status "question pending".
- Queue clarified items in Tasks.md with status "open" in the Tasks.md format, so /develop picks them up. Never overwrite existing entries, only append.
- Then continue with the next entry.
5. At the end, a short tally: approved, rejected (with follow-up IDs), new requirements added, still pending. Point to /develop if new tasks are queued.
