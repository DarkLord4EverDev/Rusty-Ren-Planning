# RustyRen — Agent Instructions

These instructions apply to the entire repository and are the canonical guidance for AI coding agents and human contributors. More-specific instructions in subdirectories may add constraints but must not silently contradict this file.

## 1. Project identity

RustyRen is an incremental Rust migration of the Ren'Py visual novel engine. The project starts from the original Ren'Py codebase and gradually replaces selected engine internals with Rust while preserving existing game behavior and Python-facing compatibility.

- This is **not** a clean-room rewrite and not merely a Ren'Py-inspired visual novel engine.
- Treat the official Ren'Py repository as the upstream source of truth.
- Preserve upstream history, attribution, license notices, and compatibility unless a deliberate migration decision says otherwise.
- Rust is the long-term implementation direction; Python remains in place wherever required during the transition.
- The goal is to run existing Ren'Py projects with high behavioral and project compatibility.

## 2. Source-of-truth hierarchy

When information conflicts, use this order:

1. Accepted project decisions in `docs/decisions/`.
2. Approved specifications in `docs/specifications/` and compatibility documents.
3. Current implementation and its tests.
4. Recorded research in `docs/research/`.
5. The exact pinned upstream Ren'Py source and documentation.
6. Proposals and informal discussion.

A proposal is not an accepted decision. Do not turn an idea from a chat or issue into an architectural fact without recording and approving it.

## 3. Upstream and migration discipline

- Keep a clearly identified upstream remote and record the exact upstream tag and commit used for each baseline.
- Do not rewrite or discard upstream Git history when importing the original codebase.
- Keep upstream synchronization separate from Rust migration commits where practical.
- Never overwrite upstream files wholesale merely to make them Rust-shaped.
- Before changing a subsystem, trace its callers, data structures, tests, Python API surface, and platform assumptions.
- Prefer narrow Rust components behind stable, testable boundaries; retain the Python implementation as a fallback until parity is demonstrated.
- Do not remove a Python path or compatibility shim just because a Rust replacement compiles.
- Do not mix unrelated upstream merges with migration changes in one commit.
- Record the origin and license of every reused or copied component. Preserve copyright and license notices.
- Audit third-party and bundled dependencies before redistributing modified or derived code. Do not assume the entire repository has one license.
- Distinguish verified, observed, inferred, unknown, and proposed statements.
- Do not infer behavior from a function or class name alone; trace relevant callers and tests.

## 4. Architecture principles

- Migrate incrementally; do not mechanically translate Python files one by one.
- Select migration boundaries based on dependency graphs, runtime ownership, performance needs, and compatibility risk.
- Preserve Ren'Py's observable behavior, including edge cases, Python interactions, rollback, saves, and platform-specific behavior.
- Keep Python interoperability explicit. Embedding CPython does not automatically reproduce Ren'Py semantics.
- Avoid premature crate proliferation. Create Rust crates when ownership and dependency boundaries are understood.
- Do not choose graphics, audio, scripting, serialization, or async dependencies without documenting requirements and trade-offs.
- Avoid unsafe Rust unless necessary, narrowly scoped, documented, and justified.
- Keep platform-specific code behind deliberate interfaces.

## 5. Compatibility and testing

- Establish and preserve a runnable upstream baseline before invasive migration work.
- Every migrated behavior needs focused tests.
- Prefer fixtures derived from minimal Ren'Py projects and upstream test cases.
- Where possible, run equivalent fixtures against the unmodified upstream engine and the migrated implementation, then compare observable results.
- Keep tests for both the Rust implementation and the retained Python fallback during transition.
- Record intentional differences explicitly.
- Add regression tests for fixed bugs.
- Never report a test as passing unless it was actually run; include the command and relevant result.
- Do not claim compatibility from a narrow demonstration.

## 6. Rust engineering conventions

- Follow the repository's pinned toolchain and formatting/lint configuration once established.
- Use idiomatic, safe Rust and explicit error types.
- Keep public APIs minimal until their stability is justified.
- Document non-obvious invariants and compatibility behavior.
- Avoid unnecessary dependencies and duplicated functionality.
- Run the narrowest relevant tests first, then formatting, linting, and broader tests as appropriate.
- Do not claim Cargo checks are available until a Rust workspace or crate exists.

## 7. AI agent workflow

Before making changes:

1. Read this file and any more-specific instructions.
2. Inspect the relevant upstream and project files, tests, and decisions.
3. Identify the task's acceptance criteria and compatibility implications.
4. Record the upstream version/commit being examined.
5. For implementation work, identify a small migration boundary and its fallback behavior.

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

## 9. Current phase

The project is preparing its upstream-derived migration workspace. The current GitHub repository still contains the initial project documentation; it has not yet been populated with the Ren'Py source tree or established as a GitHub fork. Do not claim otherwise.

The first milestone is to establish the upstream-derived working tree, verify that the original engine still runs, record a baseline, and only then choose the first subsystem to migrate. Do not start broad Rust rewrites before that baseline exists.
