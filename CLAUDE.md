# <ProjectName> — LyraStarterGame

## Project

- Template/origin: <"Lyra sample via Fab">
- Engine: shared source build at `T:\UnrealDev\Engine\UnrealEngine`
  (tracks `release`, 5.8.0) — do not assume engine changes are scoped
  to this project alone.
- GitHub: `github.com/asim-naseer/LyraStarterGame` (private)
- Target platforms: <PC / Android / iOS / combination>

## Git / LFS

- `.gitignore` and `.gitattributes` copied from
  `T:\UnrealDev\_templates\` — don't diverge without updating the
  templates and noting it in the root CLAUDE.md's cross-game log.
- LFS tracks `.uasset`, `.umap`, `.fbx`, images, audio, video — verify
  with `git lfs ls-files` after any large content commit, before
  pushing.
- **Single branch.** All work happens on `main` — no per-task branches.
  (Tasks are separated by docs, not branches; see the task doc convention
  below.)
- **`lyra-pristine`** tags the unmodified Lyra import (`b917f6d`). Use
  `git diff lyra-pristine -- <path>` to see everything that has diverged
  from stock Lyra — essential when reading Epic's code, so you never
  mistake a local edit for upstream behaviour.
- `.claude/notes/` is tracked; `.claude/settings.local.json` is ignored
  (per-machine).

## Build

Regenerate project files if needed:
```powershell
T:\UnrealDev\Engine\UnrealEngine\Engine\Build\BatchFiles\GenerateProjectFiles.bat -project="T:\UnrealDev\Games\LyraStarterGame\LyraStarterGame.uproject" -game
```

## Guardrail: shared engine, parallel builds

This project builds against a shared engine used by other game repos.
Before triggering a build, check whether another Claude Code session
(root, engine, or another game) is already mid-build against the same
engine path — UBT's mutex is keyed to engine path, and parallel cook
operations risk local DerivedDataCache corruption.

## Working convention: task docs

Work in this repo is organised into **tasks**, each with its own doc under
`.claude/notes/tasks/NNN-slug.md`. **Exactly one task is active at a time**,
named by the pointer in `.claude/notes/ACTIVE.md`.

At the start of a session: read `ACTIVE.md`, then read the task doc it points
at, and work only within that task's scope. Append findings to that task's
**Log** as you go.

To switch tasks: update the pointer in `ACTIVE.md` and mark the outgoing task
`paused` or `done` in its own doc. Don't work two tasks at once — start a new
task doc instead.

**Keep global things out of task docs.** Anything durable and project-wide —
build steps, git/LFS rules, engine assumptions, coding conventions,
architecture decisions — belongs in this file (or the root
`T:\UnrealDev\CLAUDE.md` if it spans repos). Task docs hold only the
in-progress work, open questions, and log for that one task; they're expected
to go stale once the task is done.

## Conventions / decisions specific to this project

<Fill in as they come up — coding conventions, architecture choices,
anything that would waste time to rediscover in a future session.>
