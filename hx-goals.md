# `hx-goals`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Discovery and planning

## What it does

Sets the product goal and OKR objectives and records measurable key results, each with a metric, numeric baseline and target, unit and deadline, in goals.toon.

## When to use it

**Use it when** a vision exists and the team needs goals it can measure.

**Example** Set a quarterly target for how long it takes users to see a completed import.

## Start

```sh
hx start .agents/skills/hx-goals
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "set goals"`.

## Inputs and outputs

- Input `period` (string, optional).
- Input `depth` (string, optional).
- Output `goals` (toon).
- Output `readable-goals` (md).

## Steps and gates

1. **Set the product goal and objectives.** Record the product goal and one to three objectives for the period.
   Gates `toon-schema {workflow.product_dir}/_unhooked/goals.toon goals`.
2. **Record measurable key results.** Give every objective at least one key result with a numeric baseline and target, a unit and a real deadline.
   Gates `toon-schema {workflow.product_dir}/_unhooked/goals.toon goals`.
3. **Check and render the goals.** Prove the goals passes its gates and write the readable file.
   Gates `cmd-exit-0 hx plan check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-goals/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-goals.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
