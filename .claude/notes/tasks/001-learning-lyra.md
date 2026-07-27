# 001 — Learning Lyra

- **Status:** active
- **Started:** 2026-07-27
- **Goal:** Build a working mental model of how Lyra is architected — enough to
  confidently extend it, not just run it.

## Scope

In scope: reading and tracing Lyra's own systems (C++ in `Source/LyraGame`,
the Lyra-specific plugins, and the data assets that wire them together).
Small throwaway experiments are fine if they answer a question.

Out of scope: engine-side changes, git/LFS setup, build toolchain, anything
that applies to the whole `T:\UnrealDev` tree — those live in CLAUDE.md or the
root session.

## Open questions

_(the running list — add as they come up, strike through when answered)_

- How does the Experience / Game Feature system decide what gets loaded into a match?
- How does the Ability System (GAS) layer get set up per-pawn, and where do
  input bindings actually bind to abilities?
- What is the Pawn / Pawn Data / Character Part split really buying us?
- How do `GreenRoom` / `RedRoom` / `PocketWorlds` fit in?

## Map of the territory

_(first pass, from directory structure only — correct this as I actually read code)_

- `Source/LyraGame` — the game module. Main body of Lyra's C++.
- `Source/LyraEditor` — editor-only tooling.
- Targets: Client / Server / Editor, each × `Steam`, `EOS`, `SteamEOS` online variants.
- Plugins:
  - `GameFeatures` — Lyra's own game-feature plugin content
  - `CommonGame`, `CommonUser`, `CommonLoadingScreen`, `CommonStartupLoadingScreen` — UI/session framing on top of CommonUI
  - `GameplayMessageRouter` — decoupled pub/sub messaging
  - `ModularGameplayActors` — actor bases that accept game-feature extensions
  - `GameSettings`, `GameSubtitles`, `UIExtension`, `AsyncMixin`
  - `PocketWorlds`, `GreenRoom`, `RedRoom`
  - `LyraExampleContent`, `LyraExtTool`

## Log

_(append-only: what I looked at, what I concluded)_

### 2026-07-27
- Task created. Repo is pristine Lyra from Fab (single commit `b917f6d`),
  editor binaries already built against the shared 5.8.0 source engine.
- Session was spent on setup, not on Lyra itself. Established the task-doc
  convention, fixed `.gitignore` (`*.slnx`, `.claude/settings.local.json`),
  tagged `lyra-pristine`, committed + pushed as `0140c89`.
- **No Lyra code has been read yet.** All four open questions above are
  still open.

## NEXT STEP (resume here)

Start on the **Experience / Game Feature system** — the first open question.
It's the spine the rest of Lyra hangs off: it decides at runtime which
abilities, input configs, and pawn data get pushed into a match, and it's
the part that differs most from stock UE.

Suggested entry points (unverified — locate them first):
- `Source/LyraGame/GameModes/` — look for `LyraExperienceDefinition`,
  `LyraExperienceManagerComponent`, `LyraGameMode`
- `Plugins/GameFeatures/` — the shipped game-feature plugins, to see what a
  real experience actually declares
- Trace: how does a map/playlist choice end up selecting an Experience, and
  what does the Experience then load?

Useful while reading: `git diff lyra-pristine -- <path>` confirms whether
anything is a local edit vs. stock Epic code (currently nothing is).

## Notes / conclusions

_(distilled findings worth keeping — promote anything durable and
project-wide into CLAUDE.md instead of leaving it here)_
