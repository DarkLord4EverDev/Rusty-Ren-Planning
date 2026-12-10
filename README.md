# RustyRen

RustyRen is an incremental Rust migration of the [Ren'Py visual novel engine](https://github.com/renpy/renpy).

The goal is to start from the original engine and gradually replace selected internals with Rust while preserving the behavior and compatibility that existing Ren'Py games depend on.

**We are migrating Ren'Py to Rust, not starting over with a smaller visual-novel engine.**

## How the migration works

1. Preserve the original Ren'Py source and Git history.
2. Establish a reproducible, runnable upstream baseline.
3. Understand a subsystem's behavior, dependencies, and Python-facing interfaces.
4. Introduce a Rust implementation behind a narrow boundary.
5. Compare it against the original implementation and upstream tests.
6. Keep the original Python path as a fallback until behavioral parity is demonstrated.
7. Repeat subsystem by subsystem.

Python will remain part of the engine during the transition. The project will not mechanically translate files or remove compatibility paths just to increase the amount of Rust code.

## Project status

**Migration setup.** The current repository contains project instructions and planning documents. The upstream Ren'Py source tree has not yet been imported, and no Rust subsystem has been implemented.

The candidate research baseline is Ren'Py 8.6.2, tag `8.6.2.26112614`. See [project state](docs/development/project-state.md) for the exact upstream commit and current setup status.

## Development guidelines

- [AGENTS.md](AGENTS.md) is the canonical guide for contributors and AI coding agents.
- [CONTRIBUTING.md](CONTRIBUTING.md) explains how to contribute.
- Accepted architecture decisions live in [docs/decisions](docs/decisions/).
- Upstream behavior and migration findings belong in [docs/research](docs/research/) and [docs/compatibility](docs/compatibility/).

We preserve upstream attribution and license notices. Reused code and third-party components must be reviewed under their applicable licenses.
