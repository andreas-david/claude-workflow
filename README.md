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
| **Personal skills: symlink to a local clone (recommended)** | `/define`, `/develop`, `/present` | All local sessions on this machine (terminal and desktop app) | `git pull` |
| **claude.ai account skills (in addition, for the cloud)** | Listed in the desktop app as `anthropic-skills:define` etc. | Cloud sessions, project threads, Cowork, and local sessions signed in with the account | Save the new version to the account after each change |
| Plugin | `/workflow:define`, `/workflow:develop`, `/workflow:present` | Wherever the plugin is installed | Automatic |

Cloud sessions do not read `~/.claude/skills/` on your machine, and the `anthropic-skills:` prefix of account skills cannot be changed. For short names in the cloud too, commit the skills to `.claude/skills/` in the repository you work in.

### Local sessions: symlink to a clone

```
git clone https://github.com/andreas-david/claude-workflow ~/claude-workflow
mkdir -p ~/.claude/skills
for s in define develop present; do ln -sfn ~/claude-workflow/skills/$s ~/.claude/skills/$s; done
```

If `~/.claude/skills/define` (or `develop`, `present`) already exists as a real folder, move it away first. Start a new session, then type `/define`. Updates only need `git -C ~/claude-workflow pull` (e.g. as a cron job).

If the account skills are on as well, the menu shows both. `/define` runs the personal skill, `/anthropic-skills:define` the account skill.

### Cloud sessions: claude.ai account skills

Save the three skills to the account, either by asking Claude to propose them from this repo and saving the review cards, or by uploading them at [claude.ai/customize/skills/yours](https://claude.ai/customize/skills/yours). Make sure they are turned on. The account is not connected to this repo: after every merged change to a `SKILL.md`, save the new version again. Sessions pick it up at their next start.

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
