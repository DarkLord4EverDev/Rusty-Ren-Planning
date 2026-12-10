# Project state

**Phase:** Research and architecture  
**Implementation status:** Not started  
**Compatibility target:** Not yet formally pinned  
**Last updated:** 2026-12-10

## Project goal

Build an independent, Rust-native reimplementation of Ren'Py that can eventually execute existing Ren'Py games with high behavioral compatibility.

## Current decisions

- The project is independent; it is not a fork of the official Ren'Py repository.
- Official Ren'Py source and documentation are the reference implementation and behavioral oracle.
- Compatibility is the primary product goal.
- Rust is the long-term engine implementation foundation.
- Python compatibility is a major architectural requirement and must be investigated rather than assumed solved by embedding CPython.
- The initial phase is research and architecture, not broad runtime implementation.

## Not decided yet

- Exact Ren'Py compatibility target and upstream pin.
- Python version and embedding strategy.
- Script grammar and compiled-script compatibility scope.
- Rendering and audio technology.
- Save-file and rollback compatibility strategy.
- Workspace crate boundaries.
- Supported platforms and release strategy.
- Project license and third-party dependency policy.

## Immediate next steps

1. Pin a Ren'Py upstream version for research.
2. Map the language parser, AST, script execution, and Python integration.
3. Investigate rollback and save/load semantics.
4. Map rendering, screen language, ATL, and displayables.
5. Investigate .rpyc and .rpa formats.
6. Design a differential compatibility test harness.
7. Record foundational decisions as ADRs before implementation.

Update this file when accepted decisions or project status change. Do not use it as a substitute for detailed specifications.
