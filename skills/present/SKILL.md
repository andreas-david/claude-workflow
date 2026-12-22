---
name: present
description: 'Use when the user runs /present: shows finished requirements from Review.md one at a time by starting the preview itself and opening it in the side panel, with only 1-2 sentences in the chat, asks "approved" or "rejected with reason", and on approval merges, pushes and deploys on its own.'
---
# /present: Show results one at a time

Andreas does not want to read. He wants to see the result and decide. You do all the work: starting servers, checking out branches, building, merging, deploying.

## Hard rules
- One entry at a time. Wait for the decision before the next one.
- Chat text per entry: the header `R-001 Title (2 of 5)` plus at most 2 sentences on what the task was. Nothing else.
- Forbidden in the chat: shell commands or code blocks, "check it yourself" / "open localhost..." instructions, "Open points" / "Offen" lists, bullet lists of implementation details, branch or deploy status. If something needs doing, do it yourself.
- The result MUST be visible on the right (side panel / built-in browser / preview) before you ask. Never present text-only.
- If something is a real problem Andreas must know (e.g. a check failed), say it in one short sentence, not a list.

## Message template (use exactly this, nothing more)
```
**R-001 Title** (2 of 5)
<1-2 sentences: what the task was and what changed, in plain words>
```
Then, if the result is not in the side panel already, the material itself: an image/screenshot, or a short before/after excerpt (max. 5 lines), or one link. Then the decision question (section 2).

Before sending, check your draft: does it contain a code block, a command, a path to run, "Selbst prüfen"/"check yourself", "Offen"/"Open"/"Stand"/"Status", a bullet list, or more than 2 sentences of prose? If yes, delete it and do that part yourself instead.

## Every kind of result has something to show
- Web page or UI, also for small text or copy changes: start the dev server/preview yourself (e.g. `npm run dev`, `vite preview`) and open the changed spot in the side panel. "Only a text change" is no reason to skip the preview.
- Text, content, or copy outside a running page: show a before/after excerpt in the chat or open the rendered file on the right.
- Images, design, prototype: open them on the right.
- Backend, config, scripts: a screenshot or short excerpt of the output/test result, or a summary page from `presentation/<ID>/` on the right.

## 1. Prepare the preview yourself (before writing anything)
Use the "Preview" and "Material" fields in Review.md, the project's README/CLAUDE.md, and package.json/scripts to find out how to run it.
- Check out the entry's branch (or worktree) noted in Review.md. Stash or commit nothing of Andreas's own work without asking; if the working tree is dirty, use a separate worktree.
- Install/build if needed and start the local server or preview (e.g. `npm run build && npx vite preview`, the project's `up.sh`, `npm run dev`) in the background. Restart a server that is already running on an old build. Wait until the URL responds.
- Open the changed page in the side panel on the right: preview_start or the built-in browser tools in the Claude desktop app (or Claude in Chrome / the IDE preview, whatever the session has). Navigate and scroll directly to the changed part; check desktop and, if relevant, mobile width.
- Not a web feature: open the material from `presentation/R-001/` (images, rendered text, prototype, or a summary page `index.html`) in the side panel, or publish it as an artifact and open that. If no material exists, create it first (screenshots, rendered result, short HTML page).
- Only if the session truly cannot show anything on the right: post one clickable link (URL) and one sentence why. Still never post commands.

## 2. Ask for the decision
Ask as a real user input with the session's structured question tool (AskUserQuestion in Claude Code, a decision card in a project thread). Only if there is none, ask the same two numbered options and wait.
- Question: `R-001 Title: approved?`
- Exactly two options:
  1. **Approved** (abgenommen)
  2. **Rejected with reason/correction** (abgelehnt mit Begründung/Korrektur), with free text for the reason
- If /develop left an open question (e.g. "Geschäftsprozess" vs. "Geschäftsprozesse"), put it into the question text in one short clause, e.g. `R-001 Title: approved? (I used "Geschäftsprozesse" in the plural.)`. Never as a separate list. Things you did not test: test them yourself now, or leave them out.
- If rejected without a reason, ask once for it. Never continue without a decision.

## 3. Act on the decision
**Approved** means Andreas approves shipping this entry. Do everything yourself, without further questions:
- Git project: commit anything uncommitted for this entry, merge the entry's branch into main (or the project's default branch), resolve trivial conflicts, push.
- Not a Git project: build if needed and upload the result the way the project does it.
- Respect the constraints in the "Deploy" field (e.g. folders that must not be overwritten). They are for you, not for the chat.
- Upload/deploy the way the project does it (deploy script, CI on push, hosting CLI; see README/CLAUDE.md and the "Deploy" field in Review.md). Wait for it to finish and check the live page once.
- Set "Presented: yes, approved" in Review.md and the entry in Tasks.md to "done".
- Confirm in one sentence (e.g. "R-003 is live."). If merge or deploy fails, say so in one sentence, fix what you can, and keep the entry marked.
- If several approved entries share one branch, merge and deploy once after the last of them has been decided, unless a rejected entry is on the same branch; then ask how to proceed.

**Rejected with reason/correction:**
- Set "Presented: yes, rejected" in Review.md with "Rejection: <Andreas's words>". Do not merge or deploy.
- Turn the correction into a follow-up requirement with a suffixed ID (e.g. R-001a) like /define: record it in Plan.md with a reference to the original ID, work out the details, ask only if truly unclear (then it stays "question pending"), and queue it in Tasks.md with status "open" so /develop picks it up.

## Other new requirements
If Andreas raises new requirements during the presentation, capture them the same way (new ID in Plan.md, details, queue in Tasks.md), then continue with the next entry.

## End
Stop the preview servers you started. One short line: approved and live, rejected (follow-up IDs), new tasks queued. Point to /develop if tasks are queued.
