# Contributing to RustyRen

RustyRen is in its research and architecture phase. Contributions that reduce uncertainty are especially useful: source investigations, minimal experiments, compatibility fixtures, and carefully reasoned specifications.

## Before starting

1. Read [AGENTS.md](AGENTS.md).
2. Check existing documentation and decisions to avoid duplicating work.
3. For Ren'Py behavior, identify the exact upstream version being investigated.
4. Open or discuss a focused issue when the work changes architecture or project scope.

## Research contributions

A useful research note should include:

- Question being investigated.
- Upstream Ren'Py version, tag, or commit.
- Relevant official documentation and source paths.
- Reproduction steps or a minimal example where possible.
- Findings, with verified facts separated from inference.
- Compatibility implications for RustyRen.
- Open questions and recommended next investigation.

Do not present assumptions as facts.

## Code contributions

When implementation begins:

- Keep changes focused and testable.
- Add tests for new behavior and regressions.
- Preserve compatibility behavior deliberately.
- Explain new dependencies and unsafe code.
- Run relevant formatting, lint, and test commands.
- Include the exact checks run in the pull request description.

## Pull requests

A pull request should explain:

1. What problem it solves.
2. Why the approach is appropriate.
3. Which compatibility behavior is affected.
4. What tests or experiments were run.
5. Known limitations and follow-up work.

Avoid claiming broad Ren'Py compatibility based on a limited set of tests.
