# RustyRen — Agent Instructions

These instructions apply to the entire repository and are the canonical guidance for AI coding agents and human contributors. More-specific instructions in subdirectories may add constraints but must not silently contradict this file.

## 1. Project identity

RustyRen is an independent, Rust-native reimplementation of the Ren'Py visual novel engine. The long-term goal is to run existing Ren'Py projects with high behavioral compatibility.

- This is **not** a fork of the official Ren'Py repository.
- The official Ren'Py source and documentation are reference material and behavioral oracles.
- Compatibility is the product goal; Rust is the implementation foundation.
- Do not reduce the project to a basic visual-novel engine or assume that supporting dialogue, menus, and images is sufficient.

## 2. Source-of-truth hierarchy

When information conflicts, use this order:

1. Accepted project decisions in `docs/decisions/`.
2. Approved specifications in `docs/specifications/` and compatibility documents.
3. Current implementation and its tests.
4. Recorded research in `docs/research/`.
5. Official Ren'Py source and documentation for the explicitly identified upstream version.
6. Proposals and informal discussion.

A proposal is not an accepted decision. Do not turn an idea from a chat or issue into an architectural fact without recording and approving it.

## 3. Research discipline

When investigating Ren'Py:

- Record the exact upstream version, tag or commit being examined.
- Prefer official source code, official documentation, and reproducible experiments.
- Cite source paths and line ranges or stable links/commit references in research notes.
- Separate **verified**, **observed**, **inferred**, **unknown**, and **proposed** statements.
- Do not infer behavior from a function or class name alone; trace relevant callers and tests.
- Do not claim full compatibility based on a narrow demonstration.
- Treat compiled scripts, archives, Python behavior, rollback, save/load, screens, ATL, displayables, and platform behavior as separate research areas.
- Never invent upstream APIs, file formats, test outcomes, or benchmarks.

## 4. Architecture principles

- Keep the engine Rust-native over the long term.
- Preserve Python compatibility where game behavior requires it; do not assume embedding CPython automatically reproduces Ren'Py semantics.
- Design explicit boundaries between parsing, script representation, execution, Python interoperability, game state, rendering, audio, persistence, and platform services.
- Avoid premature crate proliferation. Create crates when ownership and dependency boundaries are understood.
- Prefer small interfaces and testable components over speculative abstraction frameworks.
- Do not choose a graphics, audio, scripting, serialization, or async dependency without documenting the requirements and trade-offs.
- Avoid unsafe Rust unless necessary, narrowly scoped, documented, and justified.
- Keep platform-specific code behind deliberate interfaces.

## 5. Compatibility and testing

- Every implemented language or runtime feature should have focused tests.
- Prefer fixtures derived from minimal Ren'Py projects and documented upstream behavior.
- Where possible, run equivalent fixtures on the pinned official Ren'Py version and RustyRen, then compare observable results.
- Record intentional differences explicitly.
- Add regression tests for fixed bugs.
- Never report a test as passing unless it was actually run; include the command and relevant result.
- Do not create fake snapshots or expected outputs merely to make tests pass.

## 6. Rust engineering conventions

Once Rust code exists:

- Follow the repository's pinned toolchain and formatting/lint configuration.
- Use idiomatic, safe Rust and explicit error types.
- Keep public APIs minimal until their stability is justified.
- Document non-obvious invariants and compatibility behavior.
- Avoid unnecessary dependencies and duplicated functionality.
- Run the narrowest relevant tests first, then formatting, linting, and broader tests as appropriate.
- Do not add a dependency solely because it is popular or convenient; explain why it fits.

Do not invent build commands or claim Cargo checks are available before a Cargo workspace exists.

## 7. AI agent workflow

Before making changes:

1. Read this file and any more-specific instructions.
2. Inspect the relevant files, tests, and recent decisions.
3. Identify the task's acceptance criteria and compatibility implications.
4. For research tasks, verify claims against the pinned upstream source.
5. For implementation tasks, make the smallest coherent change.

While working:

- Do not rewrite unrelated files.
- Do not silently change project goals, compatibility targets, licenses, or architectural decisions.
- Do not add generated files, dependencies, or tooling without a clear need.
- Keep documentation synchronized with behavior.
- If a requirement is ambiguous and materially affects architecture, explain the ambiguity before committing to an assumption.

Before finishing:

- Review the complete diff.
- Run relevant checks that actually exist.
- Report changed files, tests run and not run, known limitations, and unresolved questions.
- Identify assumptions and follow-up work.
- Never claim to have pushed, committed, deployed, or tested something unless that action succeeded.

## 8. Documentation and decision records

- Put durable architecture research in `docs/research/`.
- Put normative behavior and implementation requirements in `docs/specifications/`.
- Put compatibility findings in `docs/compatibility/`.
- Put accepted architectural decisions in `docs/decisions/` using numbered ADRs.
- Keep project status and next steps current.
- Prefer concise, evidence-backed documents over large speculative plans.

## 9. Scope guardrails

The current project phase is research and architecture. Do not start implementing a full runtime, create a large crate workspace, or select foundational dependencies until the relevant research and decisions justify those steps.
