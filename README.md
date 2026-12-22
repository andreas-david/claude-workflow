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

## Installation

| Way | Commands | Available in | Updates |
|---|---|---|---|
| **claude.ai account skills (recommended)** | `/define`, `/develop`, `/present` | All Claude Code sessions signed in with the account: terminal, cloud, project threads, Cowork | Save the new version to the account after each change |
| Symlink to a local clone | `/define`, `/develop`, `/present` | Local sessions on this machine only | `git pull` |
| Plugin | `/workflow:define`, `/workflow:develop`, `/workflow:present` | Wherever the plugin is installed | Automatic |

Use one way only. A copy in `~/.claude/skills/` takes precedence over the account skill of the same name, so an old copy there hides the current version.

### Recommended: claude.ai account skills

1. Save the three skills to the account, either by asking Claude to propose them from this repo and saving the review cards, or by uploading them at [claude.ai/customize/skills/yours](https://claude.ai/customize/skills/yours). Make sure they are turned on.
2. In the terminal, sign in with `/login` using the same account (Claude Code v2.1.273 or later) and restart Claude Code. Account skills are downloaded at session start.
3. Run `/skills`: the three skills are listed under `claude.ai sync`.
4. If present, remove old copies: `~/.claude/skills/define`, `~/.claude/skills/develop`, `~/.claude/skills/present`.

The account is not connected to this repo. After every merged change to a `SKILL.md`, save the new version to the account again. Sessions pick it up at their next start.

### Alternative: symlink to a local clone

For local sessions only, with updates through Git:

```
git clone https://github.com/andreas-david/claude-workflow ~/claude-workflow
mkdir -p ~/.claude/skills
for s in define develop present; do ln -sfn ~/claude-workflow/skills/$s ~/.claude/skills/$s; done
```

If `~/.claude/skills/define` (or `develop`, `present`) already exists as a real folder, remove it first. Updates then only need `git -C ~/claude-workflow pull` (e.g. as a cron job).

### Alternative: plugin (auto-updating, with prefix)

This repo is also a Claude Code plugin marketplace. Plugin skills always carry the plugin name as a prefix, so the commands are `/workflow:define`, `/workflow:develop`, `/workflow:present`.

```
/plugin marketplace add andreas-david/claude-workflow
/plugin install workflow@claude-workflow
```

Then turn on auto-update: run `/plugin`, open **Marketplaces**, select `claude-workflow`, and choose **Enable auto-update**. To update by hand: `/plugin marketplace update claude-workflow`.

`plugin.json` deliberately has no `version` field, so every commit to `main` counts as a new version. If you add a `version` field later, bump it with every change, otherwise installations will not update.

## Editing the skills

Keep the `description` in each `SKILL.md` in single quotes. It contains colons, and without quotes the frontmatter is not valid YAML.
