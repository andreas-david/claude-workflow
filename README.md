# claude-workflow

Three Claude skills for a simple workflow from requirement to approval.

## Flow

1. **`/define`**: Capture requirements. They are stored as raw text in `Plan.md`, worked out in detail, unclear points are clarified, and clarified requirements are queued in `Tasks.md`.
2. **`/develop`**: Open entries in `Tasks.md` are implemented and verified one after another, autonomously. Each finished requirement is logged in `Review.md`. Blockers are marked and work continues with the next entry.
3. **`/present`**: Results from `Review.md` are presented one by one. For each entry: approve, change, or reject. New requirements and change requests raised during the presentation are captured in `Plan.md`, clarified, and queued in `Tasks.md`, so the next `/develop` picks them up.

```
/define  -> Plan.md + Tasks.md
/develop -> Review.md
/present -> approval, or new requirements -> Plan.md + Tasks.md -> /develop
```

The loop repeats until everything is approved.

## Installation

Copy the folders under `skills/` to `~/.claude/skills/` (global) or `.claude/skills/` (per project).
