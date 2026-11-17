# `hx-flow`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Routing and operations

## What it does

Routes a request to the single hx skill that handles it and starts that skill.

## When to use it

**Use it when** the person states work without naming a skill, or asks what to do next.

**Example** Route a request to specify DEMO-42 to the specification skill and start its first step.

## Start

```sh
hx start .agents/skills/hx-flow
```

Run from the root of a project initialized with `hx init`. The basic and full packs include this skill. You can also choose it in a custom pack.

This skill is the router. Start it explicitly to hand a request to the matching skill or flow.

## Inputs and outputs

- Input `request` (text, required).
- Output `started-run` (state).

## Steps and gates

1. **Route the request.** Choose exactly one skill for the request, decided by code.
2. **Hand off.** Start the chosen skill or flow and hand over to its first step.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-flow/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-flow.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
