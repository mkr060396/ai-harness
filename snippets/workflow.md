## Workflow

One feature (from `PLAN.md`) at a time, each on its own `feat/<slug>` branch. Skills in
`.claude/skills/`, started by the user:

1. `/spec <feature>`: spec + recommended mode, one approval
2. `/implement` or `/implement learn`: build it (`learn` = the user writes the key parts)
3. `/verify`: all checks, done-criteria with evidence, `reviewer` agent
4. `/finish`: update `PLAN.md`, draft commit + PR (the user approves git)

- Anytime: `/research <topic>` before a new library or pattern. Every ~3 features: `/retro`.
- A Stop hook runs the `quickChecks` from `.claude/harness.json` when source files have
  uncommitted changes.
- New ideas go in the Parking lot in `PLAN.md`, not into the current feature.
- Git: the user runs it, or approves it first.
