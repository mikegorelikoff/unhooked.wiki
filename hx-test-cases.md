# `hx-test-cases`

[Skill reference](Skills) · [Workflow map](Workflow-map) · QA and release

## What it does

Derives test cases from the spec's criteria and scenarios before code, each with a level and a command, and records them in the artifact's test plan.

## When to use it

**Use it when** scenarios exist and tests must be planned before implementation.

**Example** Plan a case for the first import, a repeated request and a retry after a worker restarts.

## Start

```sh
hx start .agents/skills/hx-test-cases
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "derive test cases"`.

**Related prerequisites** [`hx-spec`](hx-spec).

## Inputs and outputs

- Input `artifact` (artifact, required).
- Output `test-plan` (toon).

## Steps and gates

1. **Read criteria and scenarios.** Know what must be tested.
2. **Design the cases.** Decide level and command per case.
3. **Record the cases.** Put the cases into the test plan.
   Gates `cmd-exit-0 hx artifact check`, `ac-has-scenario`, `tests-cover-criteria`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-test-cases/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-test-cases.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
