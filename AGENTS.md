# AGENTS.md

## Overview

`sandbox` is a scratchpad and testing repository in `jae-labs` used for experimenting with workflows, automation, and tooling.

## CI/CD Conventions

- Consumer workflows are thin declarative callers targeting `jae-labs/.github` at `@main` (see `jae-labs/.github/AGENTS.md` for full org policy).
- Preserve `CI Gate` as the required check and keep `concurrency.cancel-in-progress` restricted to `pull_request` events so `main` pushes are never cancelled.

## Constraints

- All changes go through a pull request with passing `CI Gate`.
- Never commit secrets or credentials.
