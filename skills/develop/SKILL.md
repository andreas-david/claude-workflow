---
name: develop
description: 'Use when the user runs /develop: picks a sensible order for the open requirements in Tasks.md, works through them on its own with a live checklist, uses subagents where that is faster or for independent review, and logs each finished one in Review.md.'
---
# /develop: Work through requirements autonomously

## Live checklist (required)
Show a checklist that is kept up to date the whole time, so Andreas can see progress at a glance.
- Use the session's task/checklist tool if there is one (e.g. TodoWrite or TaskCreate/TaskUpdate in Claude Code, a progress checklist in a project thread). Only if there is none, print the checklist as Markdown after every status change.
- Create it right after choosing the execution order (step 2): one line per entry in that order, e.g. `R-003 Data model`, plus a final line `Summary`.
- Update it at every change, not only at the end: mark the entry in progress when you start it, done when it is verified, and mark blocked/failed entries with a short reason (e.g. `R-002 Typo fix (waiting for Andreas: which wording?)`).
- Only one entry is in progress at a time, unless subagents work on several in parallel; then mark each of them in progress.
- When the order is re-evaluated, reorder the checklist too.

## Subagents
Use subagents when they make the work faster or the result more reliable. You (the main agent) stay responsible for the plan, Tasks.md, Review.md, the checklist and all commits; subagents never edit these files.
- Parallel implementation: entries that are independent and touch disjoint files may be handed to subagents in parallel (in a Git repo, prefer an isolated worktree per subagent and merge the results yourself). Entries that share files or depend on each other stay sequential.
- Research: use a subagent to explore a large codebase or look up docs when that would otherwise fill your context.
- Independent review: after implementing an entry, let a fresh subagent check the change against the entry's acceptance criteria and look for bugs (it reads the diff and runs tests; it does not fix). Fix what it finds, then verify again. Do this at least for risky or larger entries.
- Give each subagent a self-contained brief: the entry from Tasks.md, relevant files, constraints, and exactly what to return.
- Do not use subagents for trivial entries where the overhead is larger than the gain.

## Presentation material (required)
Every finished entry must come with material that /present can open in the side panel to show how the task was solved. Text in the chat alone is never enough.
- Store it in `presentation/R-001/` in the project (create the folder) or reference a URL.
- Pick what shows the result best:
  - Web page or UI: the URL of the running app/page (note how to start it) plus screenshots of the changed screens, ideally before/after.
  - Prototype or design: a self-contained HTML prototype or images.
  - Texts or documents: the rendered result (HTML, Markdown, or PDF), not just the file name.
  - Backend, data, config, or refactoring without a UI: a short HTML page `presentation/R-001/index.html` with what changed, key code excerpts or a diff, and test output or sample input/output.
- When several pieces belong together, add `presentation/R-001/index.html` that combines them (images embedded, short captions), so /present can open one page.
- Take screenshots with the browser tools available in the session (built-in browser, Claude in Chrome, Playwright, or similar).

## Steps
1. Read Tasks.md and Plan.md. Collect all entries with status "open".
2. Choose the execution order yourself, not file order, to avoid rework later:
- Dependencies and shared foundations first (data model, shared modules, config).
- Entries that touch the same files are grouped together.
- Risky or architecture-shaping entries early, so their outcome can shape the rest.
- Small independent entries last.
- Note which entries can run in parallel via subagents.
Write the chosen order at the top of Tasks.md in an "Execution order" section, one line per entry with a short reason, e.g.:
## Execution order
1. R-003 Data model: foundation for R-001 and R-004
2. R-001 Login: depends on R-003, same files as R-004
3. R-004 Profile page: same files as R-001
4. R-002 Typo fix: small and independent (parallel with R-005)
After each entry, re-evaluate the remaining order if findings change the picture, and update the section with the reason.
Then create the live checklist (see above).
3. Work through the entries in that order. For each entry:
- Set status to "in progress" in Tasks.md and in the checklist.
- Implement following the steps in the entry (yourself or via a subagent); decide small deviations yourself and note them.
- Verify: run tests/build, check off each acceptance criterion; use a review subagent where useful (see above).
- In a Git repo: one commit per requirement on a shared branch, commit message with the ID (e.g. "R-001: Title"). Do not merge to main, push to production, or deploy: that happens in /present after approval.
- Create presentation material (required, see "Presentation material" below). An entry without material is not done.
- Set status to "done", tick it in the checklist, and append an entry to Review.md:
## R-001 Title
Summary: 1-2 sentences on what was requested, in plain words
Result: what was built
Branch: the branch (or worktree path) with this change
Preview: how /present starts it itself: working directory, start command(s), URL and path of the changed page (e.g. frontend/, npm run build && npx vite preview, http://localhost:4173/en#features)
Deploy: how it goes live after approval (merge to main + push, deploy script, CI, upload target) and any constraints (e.g. folders on the server that must not be overwritten)
Material: what /present shows in the side panel to prove how the task was solved, e.g. a URL of the running page, screenshots, a prototype, a rendered text/document, a before/after comparison (paths under presentation/R-001/ or URLs)
Changed files: ...
Verification: what was tested and how, result
Open points: only real questions for Andreas, one line each (/present asks them inside the approval question); test everything else yourself instead of listing it as untested
Presented: no
4. If a blocker or a question comes up that only Andreas can answer: set the entry to "waiting for Andreas", note the reason (also in the checklist), and continue with the next entry. Do not stop.
5. Record failed checks honestly; never report them as done.
6. At the end, tick "Summary" and give a short summary: done, waiting, failed. Point to /present.
