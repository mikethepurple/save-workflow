# /save setup — Bootstrap Project Plans

Interactive onboarding that discovers your projects and creates plan files. Run this once when you first install the workflow, or when you add new projects.

## What gets created

- **`PLANS.md`** at workspace root — index of all active projects with status and next actions
- **`<project>/PLAN.md`** in each active project — detailed task breakdown

## Process

### Step 1: Discover projects

Scan the workspace root for project folders. A folder is a project if it contains any of:
- `.git/`
- `package.json`
- `CLAUDE.md`
- `Cargo.toml`, `pyproject.toml`, `go.mod`, `composer.json`, `Gemfile`
- `src/` or `lib/` directory

Skip: `node_modules`, `.git`, hidden folders (except `.claude`), `dist`, `build`, `vendor`, `__pycache__`.

### Step 2: Present discoveries

List all discovered projects. For each one, show:
- Folder name
- What signals you found (git repo, package.json, etc.)
- Brief description if a README, CLAUDE.md, or package.json description exists

Ask the user: **"Which of these are active projects? (list numbers, or 'all')"**

Wait for their answer. Do not assume.

### Step 3: Gather context per project

For each project the user marked as active, read available context:
- `CLAUDE.md`, `README.md`, `PLAN.md` (if any already exist)
- `package.json` (name, description, scripts)
- Recent git log (last 10 commits) if `.git/` exists

Then ask the user for each project:
- **"What's the current status of [project]?"** — one line
- **"What are the next actions?"** — bullet points

If a `PLAN.md` already exists in that project, show them the existing content first and ask: **"Keep this, update it, or replace it?"**

### Step 4: Handle existing PLANS.md

If `PLANS.md` already exists at workspace root:
- Read it and show the user
- Ask: **"Merge new projects into this, or start fresh?"**

If it doesn't exist, create it new.

### Step 5: Write the files

**`PLANS.md`** format:
```markdown
# Active Project Plans

Index of all multi-session plans across projects. Each project has its own `PLAN.md` with detailed task breakdowns.

---

## Project Name

**Location:** `folder/PLAN.md`
**Status:** [user-provided status]

| Track | Current Status | Next Action |
|-------|---------------|-------------|
| [track] | [status] | [next] |

---
```

**`<project>/PLAN.md`** format:
```markdown
# [Project Name] — Plan

## Current Status
[user-provided status]

## Completed
- [x] [items from context or user input]

## In Progress
- [ ] [items from context or user input]

## Planned
- [ ] [items from context or user input]

## Key Decisions
- [any decisions discovered from CLAUDE.md or user input]
```

### Step 6: Confirm

List every file created or updated. Show a one-line summary of each.

## Rules

- **Always ask before writing.** Never assume project status or next actions.
- **Never overwrite without asking.** If PLAN.md or PLANS.md exists, show it first.
- **Keep it concise.** Plans are for orientation, not documentation. One line per item.
- **Respect the user's framing.** Use their words for status and next actions, don't rephrase.
- **Skip inactive projects.** Only create plans for projects the user confirms as active.
