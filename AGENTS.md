# AGENTS.md

## Overview

`sandbox` is a scratchpad and testing repository in `jae-labs` used for experimenting with workflows, automation, and tooling.

## CI/CD Conventions

- Keep `concurrency.cancel-in-progress` restricted to `pull_request` events so `main` pushes are never cancelled.

## Org Standards

Follow the shared [JAE Labs engineering standards](https://github.com/jae-labs/.github/blob/main/AGENTS.md).
