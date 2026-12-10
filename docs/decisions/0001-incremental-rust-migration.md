# ADR 0001: Incremental migration of the original Ren'Py engine to Rust

- **Status:** Accepted
- **Date:** 2026-12-10

## Context

The project goal is to run existing Ren'Py games with high behavioral compatibility. A clean-room implementation would require recreating a large surface of Python-facing APIs, runtime behavior, tooling, and platform integration before it could benefit from the original engine's working implementation.

The project direction is to begin with the original Ren'Py code and gradually replace engine internals with Rust.

## Decision

RustyRen will use an **incremental, upstream-derived migration** strategy:

1. Start from the official Ren'Py source tree and preserve its Git history.
2. Keep the upstream implementation runnable as the baseline.
3. Introduce Rust alongside Python.
4. Replace one well-understood subsystem at a time.
5. Preserve the Python implementation as a fallback until the Rust replacement demonstrates behavioral parity.
6. Use upstream tests and differential fixtures to validate behavior.
7. Preserve attribution, copyright notices, and applicable licenses.

This decision does not prescribe a mechanical Python-to-Rust file translation. Migration boundaries must be selected from evidence about dependencies, interfaces, behavior, and compatibility risk.

## Alternatives considered

### Independent clean-room Rust rewrite

Rejected as the primary approach because it discards the original implementation as a starting point and increases the amount of compatibility behavior that must be recreated before useful integration is possible.

### Mechanical file-by-file translation

Rejected because file boundaries do not necessarily represent safe subsystem boundaries. Translating files without understanding runtime ownership and Python semantics risks creating a Rust codebase that compiles but does not preserve engine behavior.

### Keep Ren'Py Python permanently and write Rust extensions only

Not selected as the long-term goal. Rust extensions may be useful during migration, but the project's stated direction is to progressively move engine responsibilities into Rust.

## Consequences

- The original engine and its tests become the behavioral baseline.
- Upstream synchronization must be managed carefully and separately from migration changes.
- Python/Rust interoperability is an early architectural concern.
- License and attribution tracking are mandatory.
- The first implementation milestone is a reproducible upstream baseline, not an immediate Rust rewrite.
- Full Rust migration may be long-running; Python compatibility may remain necessary for arbitrary game code and public APIs.

## Evidence and follow-up

- Official upstream repository: https://github.com/renpy/renpy
- Candidate research baseline: Ren'Py 8.6.2, tag `8.6.2.26112614`, peeled commit `b31387f3cdc2f642d65e4ecedbea2f47587d90cc`.
- Repository setup and source import remain to be completed.
