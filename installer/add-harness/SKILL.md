---
name: add-harness
description: Adds my AI harness (the /spec, /implement, /verify, /finish workflow) to the current project and adapts it to that project, or updates a harness that is already there.
disable-model-invocation: true
---

# Add harness

The template is in `~/projects/ai-harness`. Read its `README.md` first. If the folder is
missing, stop and ask me where it is. Never change the template from here.

**Most important rule:** skills, agents and the hook are copied **unchanged**. What differs
per project goes in `.claude/harness.json` (facts) or `CLAUDE.md` (rules).

## 1. Check the starting point

- **Template:** run `git status --short` and `git rev-parse --short HEAD` in it. With
  uncommitted changes, or no commits yet, tell me and ask me to commit there first:
  updates depend on knowing the exact version.
- **Project:** is it a git repo? If not, ask before running `git init` (the hook and the
  reviewer need git). Mention uncommitted changes, so I can commit them separately first.
- **Which case is it?**
  - No harness → **install** (steps 2–6).
  - `.claude/harness.json` exists → **update** (last section).
  - Harness skills, but no `harness.json` → an **older copy**. Do steps 2–6, but first move
    everything project-specific in the old files to `harness.json` or `CLAUDE.md`, so
    nothing is lost. An old `/ship` becomes `/finish`.

## 2. Get to know the project

Read what exists: `PLAN.md`, `CLAUDE.md`, `AGENTS.md`, `README.md`, any brief or spec in
`docs/`, the dependency file (`package.json`, `pyproject.toml`, …) and its scripts, the CI
setup, existing tests, and everything in `.claude/`. Never open `.env` files.

Work out:
- **Default branch**, and whether there's a GitHub remote.
- **Source folders.**
- **Quick checks:** type check and tests. They run at the same time, every time Claude stops
  after changing code, so they must be fast, must only read the code, and must not need a
  running server or a real database.
  They must also pass in a **fresh copy** of the repo (a clone or worktree), where generated
  files are missing. Example: Next.js needs `npx next typegen && npx tsc --noEmit`, because
  types like `PageProps` are generated.
- **Full checks:** lint, build, slow tests.
- **Preview:** is the app deployed for each branch (e.g. Vercel)? Look for proof, such as a
  `.vercel` folder or the README. Being *planned* doesn't count. If there's none: `null`.
- **Project rules:** things in the docs or code that a reviewer must know to spot a mistake.

Run each check command once, to see that it exists and passes today. If one already fails,
tell me. Don't fix it as part of this.

## 3. Ask me, once

Show a short summary: what you found, which files you'll add or change, and which commands
Claude may then run without asking. In the same message, ask only what you couldn't find
out, with a recommended answer for each. Usual ones:
- **No tests?** Recommend a test tool that fits the stack, and one small first test of real
  logic. If I say no, leave tests out of `quickChecks`.
- **No `PLAN.md`?** `/spec` needs one. Offer to write it from `snippets/PLAN.md`, based on
  the docs and a few questions. Don't invent features.
- **`PLAN.md` without sizes or a Parking lot?** Offer to add them, and mark the sizes as
  guesses.
- **A skill, agent or hook with the same name that isn't from the harness?** Never overwrite
  it. Ask.

Wait for my answer before changing anything.

## 4. Install

- Copy `.claude/skills/`, `.claude/agents/` and `.claude/hooks/` from the template, unchanged.
- Write `.claude/harness.json` with this project's values. Set `templateVersion` to the
  template's commit.
- `.claude/settings.json`: if there is one, **merge**. Keep every existing rule and hook. In
  `allow`, include only this project's own check commands and the read-only git commands from
  the template. Nothing that installs, deletes, deploys, pushes, or touches a database.
- `CLAUDE.md`: create it if it's missing. Add `snippets/workflow.md`, and the project rules
  that aren't written down there yet. Don't repeat or rewrite what's already there. If
  `CLAUDE.md` only points to `AGENTS.md`, put it in `AGENTS.md` instead.
- `.gitignore`: add `.claude/settings.local.json`, if it isn't covered.

## 5. Prove that it works

1. Run every command in `harness.json`.
2. Test the hook by piping `{}` into `node .claude/hooks/check-on-stop.mjs`:
   - With a small temporary failing test (or type error) in a source folder → exit code 2,
     and the message names the failure.
   - With that file removed → exit code 0.
   - With `{"stop_hook_active":true}` → exit code 0.
3. Check with `git status` that the temporary file is gone and only expected files changed.

## 6. Tell me the result

Keep it short: what was added, what you adapted and why, anything that failed or that you
couldn't test, and the next step (usually `/spec <n>` in a new session). Then suggest a
commit message. **Don't commit without my OK.**

## Updating a project that already has the harness

1. Compare `templateVersion` with the template's newest commit. Same → say it's up to date,
   and stop.
2. Show me what's new, in plain words, from
   `git diff <templateVersion> HEAD -- .claude snippets` in the template. If that commit
   doesn't exist there, compare the files directly.
3. Look for local edits: compare this project's skills, agents and hook with the template
   **as it was at `templateVersion`** (`git show <templateVersion>:<path>`), ignoring line
   endings. For each local edit, ask: move it to `CLAUDE.md` / `harness.json`, keep it, or
   drop it?
4. When I approve: copy the changed files, add new settings to `harness.json` without
   changing its existing values, and set the new `templateVersion`. Then do steps 5 and 6.
