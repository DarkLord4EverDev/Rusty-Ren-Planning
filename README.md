# RustyRen

RustyRen is an independent, Rust-native reimplementation of the Ren'Py visual novel engine. Its long-term goal is to run existing Ren'Py games with as much behavioral and project compatibility as practical.

**Compatibility is the product goal; Rust is the implementation foundation.**

RustyRen is not intended to be merely a Ren'Py-inspired visual novel engine, nor is this repository a fork of the official Ren'Py source. The official project is the behavioral and architectural reference.

## Project status

**Early research and architecture phase.** No compatibility level or feature-completeness claim is made yet. The initial work is to understand Ren'Py's language, runtime, Python integration, rendering, persistence, packaging, and platform requirements before committing to implementation boundaries.

## Guiding principles

1. **Compatibility before convenience.** Prefer behavior that matches Ren'Py over a simplified interpretation.
2. **Rust owns the engine.** The long-term runtime, systems architecture, and core implementation are Rust-native.
3. **Preserve Python semantics where required.** Existing games can contain arbitrary Python code and depend on Ren'Py's Python-facing APIs. Python compatibility must be researched rather than hand-waved.
4. **Measure compatibility.** Use executable fixtures and differential tests against a pinned upstream Ren'Py version.
5. **Make decisions explicit.** Record significant architectural choices and their trade-offs in Architecture Decision Records (ADRs).
6. **Keep upstream and our implementation distinct.** Track upstream behavior and versions; do not silently copy code or inherit upstream implementation assumptions.

## Development approach

- Study the official [Ren'Py repository](https://github.com/renpy/renpy) and [documentation](https://www.renpy.org/doc/html/).
- Maintain a versioned compatibility specification.
- Build small, testable vertical slices.
- Add regression tests for every discovered behavior and bug.
- Introduce workspace crates only when supported by documented architectural boundaries.

## AI-assisted development

Repository-wide contributor and coding-agent instructions live in [AGENTS.md](AGENTS.md). Tool-specific instruction files should point back to that document rather than duplicate it.

Agents must distinguish verified upstream behavior, observed behavior, assumptions, and proposals. They must not invent APIs, compatibility guarantees, test results, or project decisions.

## Current priorities

1. Establish the upstream research baseline and target Ren'Py version.
2. Document the language and runtime architecture.
3. Specify Python interoperability and runtime semantics.
4. Define the compatibility fixture and differential-testing strategy.
5. Make initial architecture decisions before creating implementation crates.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md). During the research phase, focused documentation and reproducible experiments are valuable contributions.
