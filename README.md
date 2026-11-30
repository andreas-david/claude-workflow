# claude-workflow

Three Claude skills for a simple workflow from requirement to approval.

## Flow

1. **`/define`**: Capture requirements. They are stored as raw text in `Plan.md`, worked out in detail, unclear points are clarified, and clarified requirements are queued in `Tasks.md`.
2. **`/develop`**: Shows a live checklist of all entries that is updated as work progresses. First analyzes all open entries in `Tasks.md` and picks the order itself to avoid rework: dependencies and shared foundations first, entries touching the same files together, risky ones early, small independent ones last. The chosen order is written at the top of `Tasks.md` with a reason per entry and re-checked after each entry. Then the entries are implemented and verified autonomously. Each finished requirement is logged in `Review.md`. Blockers are marked and work continues with the next entry. Where it helps, `/develop` starts subagents: to implement independent entries in parallel, to research, and to review each change independently before it is marked done.
3. **`/present`**: Results from `Review.md` are shown one at a time. `/present` starts the local server or preview itself and opens the result in the side panel on the right; the chat shows only 1-2 sentences about the task, no commands or instructions. Then it asks: **approved** or **rejected with reason/correction**. On approval it merges to main, pushes, and deploys on its own. A rejection becomes a follow-up task (e.g. `R-001a`) for the next `/develop`. New requirements raised during the presentation are captured in `Plan.md` and queued in `Tasks.md`.

```
/define  -> Plan.md + Tasks.md
/develop -> Review.md
/present -> approval, or new requirements -> Plan.md + Tasks.md -> /develop
```

The loop repeats until everything is approved.

## Installation (auto-updating)

This repo is a Claude Code plugin marketplace. Installed as a plugin, the skills update themselves whenever this repo changes.

One-time setup in Claude Code:

```
/plugin marketplace add andreas-david/claude-workflow
/plugin install workflow@claude-workflow
```

Then turn on auto-update for this marketplace: run `/plugin`, open **Marketplaces**, select `claude-workflow`, and choose **Enable auto-update**. Claude Code then pulls the latest version at startup. To update by hand at any time: `/plugin marketplace update claude-workflow`.

The skills are then available as `/workflow:define`, `/workflow:develop`, `/workflow:present`.

If you copied the skills to `~/.claude/skills/` before, delete those copies so the plugin version is used.

`plugin.json` deliberately has no `version` field, so every commit to `main` counts as a new version. If you add a `version` field later, bump it with every change, otherwise installations will not update.

### Alternative: symlink to a local clone

Without the plugin system, clone the repo and link the skills:

```
git clone https://github.com/andreas-david/claude-workflow ~/claude-workflow
for s in define develop present; do ln -sfn ~/claude-workflow/skills/$s ~/.claude/skills/$s; done
```

Updates then only need `git -C ~/claude-workflow pull` (e.g. as a cron job).
