# Save Progress

Track multi-session work with persistent project plans.

## Skills

| Skill | When to use | What it does |
|-------|-------------|-------------|
| `/save-setup` | First time, or when adding projects | Discovers projects, asks you about each, creates plan files |
| `/save` | End of every work session | Updates plans with what you did and what's next |

## File conventions

- **`PLANS.md`** (workspace root) — Index of all active projects. One table per project with status and next actions.
- **`<project>/PLAN.md`** — Detailed task breakdown per project. Sections: Completed, In Progress, Planned, Key Decisions.

## How it works

1. Install and run `/save-setup` once. It scans your workspace, finds projects, and walks you through setting up plans interactively.
2. At the end of each work session, run `/save`. It reads session context and updates the relevant plan files.
3. At the start of a new session, Claude reads PLANS.md and the relevant PLAN.md to pick up where you left off.

## Design principles

- Plans are **user-authored** — setup always asks, never assumes
- Plans are **scannable** — one line per item, no prose
- Updates are **additive** — /save never rewrites or reorganizes existing content
- Files are **plain markdown** — no tooling lock-in, readable anywhere
