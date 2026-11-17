# `hx-coach`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Routing and operations

## What it does

Reads local telemetry and shows where work gets stuck: steps that are redone, gates that fail often, budgets that are exceeded, halts that wait long.

## When to use it

**Use it when** the team wants to improve how it works with hx.

**Example** Find which gates were retried most often in the last sprint and suggest one change.

## Start

```sh
hx start .agents/skills/hx-coach
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "coach me on my workflow"`.

## Inputs and outputs

- Input `period` (string, optional).
- Output `coaching-report` (chat).

## Steps and gates

1. **Collect the numbers.** Get the facts from hx stats.
2. **Find the friction.** Find where work is redone, fails, or waits.
3. **Suggest changes.** Give concrete, small changes with their evidence.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-coach/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-coach.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
