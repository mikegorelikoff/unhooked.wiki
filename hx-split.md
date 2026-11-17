# `hx-split`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Discovery and planning

## What it does

Splits one oversized or horizontal story into thin vertical slices with SPIDR (Spike, Paths, Interfaces, Data, Rules), proposed by hx and recorded as new stories.

## When to use it

**Use it when** hx plan check reports story-oversized or story-horizontal.

**Example** Split an oversized notification story into a success path, retry path and delivery preferences.

## Start

```sh
hx start .agents/skills/hx-split
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "split this story"`.

## Inputs and outputs

- Input `story` (string, required).
- Output `stories` (toon).

## Steps and gates

1. **Read the SPIDR proposal.** Show the five SPIDR ways to split the story and agree on the ones to use.
2. **Record the slices.** Record the slices as new stories in the configured standard, each with criteria, and retire nothing silently.
   Gates `toon-schema {workflow.product_dir}/_unhooked/stories.toon stories`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-split/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-split.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
