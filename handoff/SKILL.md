---
name: handoff
description: Use when the user wants to hand off work to another agent, asks for a handoff, types /handoff, is switching sessions/agents, or needs a copy-paste summary of current state for someone else to continue.
---

# Handoff

## Overview

Produce a single copy-paste handoff block that lets a fresh agent (no prior context) resume this work cold. The next agent has ZERO memory of this conversation - the block is the only thing they get.

Core principle: **Write for an agent who knows nothing.** No pronouns referring to earlier chat, no "as discussed", no assumed context. Absolute file paths or repo-root-relative paths only.

## Steps

1. **Gather state.** Pull from what you actually did this session - do NOT invent. Check git status/branch (`git status -s`, `git branch --show-current`), recent commits, files touched, todos, and any `task_plan.md` / `progress.md` if present.
2. **Verify file references exist** before listing them. Dead paths waste the next agent's time. Cite as `path:line` where useful.
3. **Fill every section.** If a section is genuinely empty, write `None` - never delete the heading (the next agent needs to know it was considered).
4. **Output ONE fenced markdown block** so the user can copy it whole. Put the entire handoff inside a single ```` ```md ```` fence. Nothing outside the fence except a one-line "Copy below:" lead.

## Output Template

````md
# Handoff: <short task title>

## Goal
<North Star in 1-2 sentences. What "done" looks like.>

## State
- Branch: <branch> | Repo: <abs path>
- Done: <what's complete and verified>
- In progress: <what's mid-flight, where it stopped>
- Next: <the immediate next action>

## Key Files (read first)
- `path/to/file` - why it matters
- `CLAUDE.md` / `task_plan.md` / `progress.md` - if present

## Commands
- Build/run: <cmd>
- Test/verify: <cmd>
- Env/setup: <cmd or "none">

## Open Questions / Blockers
- <unresolved decision, gotcha, or thing that broke - or "None">

## Constraints / Don'ts
- <hard rules the next agent must not break - or "None">
````

## Common Mistakes

| Mistake | Fix |
|---|---|
| Referring to "the file we edited" | Name the absolute/relative path |
| Listing files that don't exist | Verify with a read/ls first |
| Claiming work done that wasn't verified | Say "written, untested" honestly |
| Dumping the whole chat history | Summarize state + decisions, not play-by-play |
| Output split across prose + block | Everything copy-relevant goes INSIDE one fence |
| Inventing next steps | Only list real, grounded next actions |

## Adapt to Project

If the project has a CLAUDE.md, task_plan.md, or progress.md, fold their current phase/scope into the Goal and State sections - the next agent will read those too, so point at them rather than duplicating them wholesale.
