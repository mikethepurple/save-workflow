# /save — Save Progress

Save all session progress to persistent plan files. Run at the end of a work session to capture what you did and what's next.

## Prerequisites

- `PLANS.md` must exist at workspace root (run `/save setup` first if it doesn't)
- At least one `<project>/PLAN.md` must exist

If these files don't exist, tell the user to run `/save setup` first and stop.

## Process

### Step 1: Identify what was worked on

Look at the current session context to determine:
- Which project(s) were modified
- What was accomplished (features added, bugs fixed, decisions made)
- What's unfinished or blocked

### Step 2: Read current plans

Read `PLANS.md` and the relevant `<project>/PLAN.md` files for projects touched this session. Note what's already tracked vs what's new.

### Step 3: Update project plans

For each project worked on, update `<project>/PLAN.md`:
- Move completed items from "In Progress" or "Planned" to "Completed" (mark with `[x]`)
- Add new in-progress items discovered this session
- Add new planned items if next steps became clear
- Update "Key Decisions" if any were made
- Do NOT remove or rewrite items you didn't work on

### Step 4: Update root index

Update `PLANS.md`:
- Update the status line for each project worked on
- Update the status table rows (current status, next action)
- Add new projects if work started on something not yet tracked
- Do NOT touch entries for projects not worked on this session

### Step 5: Update memory (if applicable)

If an auto-memory file exists (check for `.claude/` memory directory), update it with:
- New stable patterns or conventions confirmed this session
- Key architectural decisions made
- Solutions to problems that might recur

Do NOT save session-specific or temporary context to memory.

### Step 6: Confirm

Briefly list what was saved:
```
Saved:
- vanga/PLAN.md — marked wallet UX done, added API rate limiting to planned
- PLANS.md — updated vanga status
- MEMORY.md — added Supabase RLS pattern
```

## Rules

- **Only update what you know.** You have session context — use it. Don't guess about work you didn't see.
- **Be additive.** Don't reorganize, rewrite, or "clean up" existing plan content. Only add/update items related to this session's work.
- **Keep entries to one line.** Plans are scannable, not prose.
- **Preserve user voice.** If existing entries use specific terminology, match it.
- **Never delete existing items** unless the user explicitly asked to remove something during the session.
- **If PLANS.md or PLAN.md doesn't exist**, tell the user to run `/save setup` and stop. Don't create them from scratch — setup needs user input.
