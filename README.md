# AI harness

My workflow for building hobby projects with Claude Code. This folder is the **template**.

`/spec` → `/implement [learn]` → `/verify` → `/finish` · plus `/research` and `/retro`

## Use it

In any project, type:

> /add-harness

It reads the project, asks what it can't work out, installs the harness and tests it.
Run it again later to get improvements from this template.

## What's in here

| Path | What | Differs per project? |
|---|---|---|
| `.claude/skills/`, `.claude/agents/`, `.claude/hooks/` | The workflow | No: copied as they are |
| `.claude/harness.json` | Branch, check commands, preview | **Yes** |
| `.claude/settings.json` | Hook + commands Claude may run without asking | **Yes** |
| `snippets/workflow.md` | Section for the project's `CLAUDE.md` | Barely |
| `snippets/PLAN.md` | Starting point if a project has no plan | **Yes** |

The skill itself is in `~/.claude/skills/add-harness/SKILL.md`.

## Rules for changing it

- **Nothing project-specific in skills, agents or the hook.** Facts go in `harness.json`,
  rules go in the project's `CLAUDE.md`.
- **Commit every change.** Projects remember which commit they were installed from
  (`templateVersion`), and that's how updates know what's new.
- **Don't name a skill `ship` or `steward`:** Claude Code reserves those names.
