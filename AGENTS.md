# AGENTS.md

## Overview

`sandbox` is a scratchpad and testing repository in `jae-labs` used for experimenting with workflows, automation, and tooling.

## CI/CD Conventions

- Consumer workflows are thin declarative callers targeting `jae-labs/.github` at `@main` (see `jae-labs/.github/AGENTS.md` for full org policy).
- Preserve `CI Gate` as the required check and keep `concurrency.cancel-in-progress` restricted to `pull_request` events so `main` pushes are never cancelled.

## Constraints

- All changes go through a pull request with passing `CI Gate`.
- Never commit secrets or credentials.

## Testing

Follow the [JAE Labs testing guidelines](https://github.com/jae-labs/.github/blob/main/AGENTS.md#testing).

## Engineering Principles & Org Standards

Follow the shared JAE Labs [engineering principles](https://github.com/jae-labs/.github/blob/main/AGENTS.md#engineering-principles), [CI and security](https://github.com/jae-labs/.github/blob/main/AGENTS.md#ci-and-security), [dependencies and releases](https://github.com/jae-labs/.github/blob/main/AGENTS.md#dependencies-and-releases), and [pull request rules](https://github.com/jae-labs/.github/blob/main/AGENTS.md#pull-requests).
