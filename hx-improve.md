# `hx-improve`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Routing and operations

## What it does

Ranks workflow failure signals and proposes small measured edits to skills and flows.

## When to use it

**Use it when** local failure evidence and a golden evaluation runner exist.

**Example** Evaluate a small hint for a step that repeatedly fails the same gate.

## Start

```sh
hx start .agents/skills/hx-improve
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "improve a guarded flow"`.

**Related prerequisites** [`hx-spec`](hx-spec).

## Inputs and outputs

- Input `artifact` (artifact, required).
- Output `proposal` (toon).

## Steps and gates

1. **Evaluate an improvement.** Propose a measured improvement to a skill or flow.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-improve/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-improve.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
