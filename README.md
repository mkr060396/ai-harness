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

The skill itself runs from `~/.claude/skills/add-harness/SKILL.md`, a global folder that
isn't part of this (or any) git repo. A copy of it is committed here, at
`installer/add-harness/SKILL.md`, so the skill has version history and survives a lost
or wiped `~/.claude` folder.

## The installer skill: restoring and syncing it

Claude Code only looks for skills in `~/.claude/skills/`, so the committed copy on its own
doesn't make `/add-harness` work — it has to get back to that folder.

**Restore it** (e.g. on a new machine, or after `~/.claude` got wiped):

```powershell
New-Item -ItemType Directory -Force ~/.claude/skills/add-harness
Copy-Item installer/add-harness/SKILL.md ~/.claude/skills/add-harness/SKILL.md
```

**Keep the two copies in sync.** Copying drifts the moment either file is edited next, so
pick one of these:

- **Symlink (recommended):** make `~/.claude/skills/add-harness` *be* `installer/add-harness`,
  so there's really only one file and both paths see every edit immediately:

  ```powershell
  Remove-Item -Recurse -Force ~/.claude/skills/add-harness  # only if it already exists
  New-Item -ItemType SymbolicLink -Path ~/.claude/skills/add-harness `
    -Target "$PWD\installer\add-harness"
  ```

  Creating a symlink needs admin rights or Windows Developer Mode turned on.

- **Manual copy:** if you'd rather not symlink, after editing either copy, re-run the
  `Copy-Item` command above (direction depends on which one you edited) and commit.

## Rules for changing it

- **Nothing project-specific in skills, agents or the hook.** Facts go in `harness.json`,
  rules go in the project's `CLAUDE.md`.
- **Commit every change.** Projects remember which commit they were installed from
  (`templateVersion`), and that's how updates know what's new.
- **Don't name a skill `ship` or `steward`:** Claude Code reserves those names.
