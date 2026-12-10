# Project state

**Phase:** Upstream baseline and migration setup  
**Implementation status:** Original Ren'Py source not yet imported; Rust migration not started  
**Last updated:** 2026-12-10

## Project goal

Gradually transform the original Ren'Py engine into Rust, replacing subsystems incrementally while preserving existing behavior and compatibility with existing Ren'Py projects.

This is an upstream-derived migration, not a clean-room reimplementation. Python and the original implementation remain available during the transition wherever needed for compatibility and fallback.

## Accepted direction

- Start from the official Ren'Py source code and preserve its Git history.
- Maintain a clear upstream remote and a pinned baseline.
- Introduce Rust alongside the existing Python engine.
- Migrate one well-understood subsystem at a time.
- Keep the original implementation available until the Rust replacement demonstrates behavioral parity.
- Use upstream tests and differential fixtures as compatibility evidence.
- Preserve attribution, copyright notices, and applicable license terms.

## Upstream research baseline

The latest GitHub release observed during setup is Ren'Py **8.6.2**, tag `8.6.2.26112614`, published 2026-11-27.

- Upstream: https://github.com/renpy/renpy
- Release: https://github.com/renpy/renpy/releases/tag/8.6.2.26112614
- Tag object: `96cc4de15e86f6d81e7bc02389cf6fa1889eb846`
- Peeled commit: `b31387f3cdc2f642d65e4ecedbea2f47587d90cc`

This is a **candidate research baseline**, not yet a formally accepted long-term compatibility target. Reconfirm the release and inspect its build/test requirements after obtaining the source tree.

## Repository status

- `DarkLord4EverDev/Rusty-Ren` currently contains project documentation only.
- The current repository is not a GitHub fork of `renpy/renpy`.
- The branch `migration/phase-0-baseline` is being used to prepare the migration workflow.
- No upstream source files have been copied into this repository.
- No Rust workspace or engine code exists yet.

## Immediate milestone

1. Establish the upstream-derived Git working tree without losing upstream history.
2. Keep upstream synchronization and Rust migration commits distinguishable.
3. Run the unmodified upstream engine's available tests or smoke checks.
4. Record exact environment, commands, results, and known limitations.
5. Map subsystem dependencies and select one small first Rust migration.
6. Add Rust only when the first boundary and interoperability contract are understood.

## Open decisions

- Whether to rename/archive this documentation repository and create a true GitHub fork, or use a separate migration repository.
- Exact long-term Ren'Py compatibility target.
- First subsystem to migrate.
- Rust/Python interop mechanism and supported Python runtime.
- Rust workspace boundaries and dependency choices.
- Build, test, and release strategy.
- License and third-party dependency audit.

Update this file as decisions are accepted and milestones are completed. Do not claim an import, fork, baseline test, or migration that has not happened.
