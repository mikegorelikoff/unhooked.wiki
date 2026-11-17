# `hx-blind-cases`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Specification and design

## What it does

Hunts for what the spec forgot: omitted actors, failure and recovery dimensions, and operational concerns. It does NOT look for boundary values or unusual input orderings (hx-edge-cases) and does NOT look for code defects (hx-bug-hunt).

## When to use it

**Use it when** you need to widen what the spec covers, before implementation or in review.

**Example** Check whether the spec forgot operators, recovery after interruptions or support responsibilities.

## Start

```sh
hx start .agents/skills/hx-blind-cases
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "hunt blind cases"`.

## Inputs and outputs

- Input `artifact` (artifact, required).
- Output `blind-cases` (toon).

## Steps and gates

1. **Read the spec.** Know what is specified so you can see what is not.
2. **Hunt in three dimensions.** Find what is missing; give each case a type.
3. **Record the cases.** Make the cases visible to the team.
   Gates `cmd-exit-0 hx artifact check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-blind-cases/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-blind-cases.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
