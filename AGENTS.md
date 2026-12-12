# AGENTS.md

## Overview

`sandbox` is a scratchpad and testing repository in `jae-labs` used for experimenting with workflows, automation, and tooling.

## CI/CD Conventions

- Keep `concurrency.cancel-in-progress` restricted to `pull_request` events so `main` pushes are never cancelled.

## Testing

Follow the [JAE Labs testing guidelines](https://github.com/jae-labs/.github/blob/main/AGENTS.md#testing).

## Engineering Principles & Org Standards

Follow the shared JAE Labs [engineering principles](https://github.com/jae-labs/.github/blob/main/AGENTS.md#engineering-principles), [CI and security](https://github.com/jae-labs/.github/blob/main/AGENTS.md#ci-and-security), [dependencies and releases](https://github.com/jae-labs/.github/blob/main/AGENTS.md#dependencies-and-releases), and [pull request rules](https://github.com/jae-labs/.github/blob/main/AGENTS.md#pull-requests).
