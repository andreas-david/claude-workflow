# claude-workflow

Three Claude skills for a simple workflow from requirement to approval.

## Flow

1. **`/define`**: Capture requirements. They are stored as raw text in `Plan.md`, worked out in detail, unclear points are clarified, and clarified requirements are queued in `Tasks.md`.
2. **`/develop`**: First analyzes all open entries in `Tasks.md` and picks the order itself to avoid rework: dependencies and shared foundations first, entries touching the same files together, risky ones early, small independent ones last. The chosen order is written at the top of `Tasks.md` with a reason per entry and re-checked after each entry. Then the entries are implemented and verified autonomously. Each finished requirement is logged in `Review.md`. Blockers are marked and work continues with the next entry.
3. **`/present`**: Results from `Review.md` are presented one by one. For each entry: approve, change, or reject. New requirements and change requests raised during the presentation are captured in `Plan.md`, clarified, and queued in `Tasks.md`, so the next `/develop` picks them up.

```
/define  -> Plan.md + Tasks.md
/develop -> Review.md
/present -> approval, or new requirements -> Plan.md + Tasks.md -> /develop
```

The loop repeats until everything is approved.

## Installation

Copy the folders under `skills/` to `~/.claude/skills/` (global) or `.claude/skills/` (per project).
