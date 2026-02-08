---
name: something-generate-sample-mock-data-from-1d8c
description: something to generate sample/mock data from a database schema. like give it a CREATE TABLE statement and it...
version: 0.1.0
license: Apache-2.0
---

# something-generate-sample-mock-data-from-1d8c

## Purpose

Use this skill to implement and operate: something to generate sample/mock data from a database schema. like give it a CREATE TABLE statement and it spits out realistic INSERT statements. tired of making test data by hand.

## Instructions

1. Run `./scripts/run.sh --help` to inspect supported inputs.
2. Run `./scripts/run.sh "<target>"` to generate an execution plan and recommended checks.
3. Review the emitted checklist and adapt it for your repository or environment.

## Inputs

- A target name or path as the main argument.
- Optional `--context` text to provide extra constraints.

## Outputs

- A structured checklist printed to stdout.
- Exit code `0` on success and non-zero on invalid usage.

## Constraints

- This starter implementation is intentionally minimal.
- Tailor the generated checklist before using it in production workflows.
