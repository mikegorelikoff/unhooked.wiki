# `hx-estimate`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Discovery and planning

## What it does

Proposes a story-point estimate (1, 2, 3, 5, 8, 13, 21) for each story with a rationale based on comparable stories, and records the estimate the person confirms.

## When to use it

**Use it when** stories lack points or an estimate must be revisited.

**Example** Estimate an import status story against work the team already delivered and confirm the points.

## Start

```sh
hx start .agents/skills/hx-estimate
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "estimate the stories"`.

## Inputs and outputs

- Input `story` (string, optional).
- Output `stories` (toon).

## Steps and gates

1. **Propose the estimates.** Propose a size and a reason for each story that needs one.
2. **Record the confirmed estimates.** Record each estimate the person confirmed, with its rationale, and re-rank the backlog.
   Gates `toon-schema {workflow.product_dir}/_unhooked/stories.toon stories`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-estimate/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-estimate.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
