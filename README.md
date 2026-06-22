# handoff

A [Claude Code](https://claude.com/claude-code) skill that produces a single copy-paste handoff block, letting a fresh agent (with zero prior context) resume your work cold.

When you stop a session, switch agents, or hand work to someone else, the next agent remembers nothing. This skill writes the one block that carries everything they need: goal, current state, key files, commands, blockers, and constraints.

## What it does

- Gathers real session state (git branch/status, files touched, todos) — never invents.
- Verifies file references exist before listing them.
- Outputs **one** fenced markdown block you can copy whole.
- Written for an agent who knows nothing: no "as discussed", no dangling pronouns, absolute or repo-relative paths only.

## Install

Copy the `handoff/` folder into your Claude Code skills directory.

**User-level** (available in every project):

```bash
git clone https://github.com/Dukeio/handoff.git
cp -r handoff/handoff ~/.claude/skills/handoff
```

**Project-level** (this repo only):

```bash
cp -r handoff/handoff .claude/skills/handoff
```

Then restart Claude Code (or start a new session) so the skill is picked up.

## Usage

Type `/handoff`, or just ask:

- "hand this off to another agent"
- "give me a handoff block"
- "I'm switching sessions, summarize state"

The skill outputs a block like:

```md
# Handoff: <short task title>

## Goal
<what "done" looks like>

## State
- Branch / Repo
- Done / In progress / Next

## Key Files (read first)
## Commands
## Open Questions / Blockers
## Constraints / Don'ts
```

## License

MIT — see [LICENSE](LICENSE).
