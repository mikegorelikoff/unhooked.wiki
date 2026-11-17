# `hx-story-map`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Discovery and planning

## What it does

Builds the story map: the user activities left to right, epics under initiatives, features under epics, and the release lines R0 walking skeleton, R1 MVP and R2 later, so that R0 covers every activity.

## When to use it

**Use it when** initiatives exist and the work must be arranged before stories are written.

**Example** Map start, monitor and download across a first usable slice and later releases.

## Start

```sh
hx start .agents/skills/hx-story-map
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "story map"`.

## Inputs and outputs

- Input `activities` (text, optional).
- Input `depth` (string, optional).
- Output `story-map` (toon).
- Output `epics` (toon).
- Output `features` (toon).
- Output `readable-map` (md).

## Steps and gates

1. **Lay out the activities.** Record the user activities of the product, left to right, as the backbone of the map.
   Gates `toon-schema {workflow.product_dir}/_unhooked/story-map.toon story-map`.
2. **Add epics and features.** Group the work into epics under initiatives and features under epics.
   Gates `toon-schema {workflow.product_dir}/_unhooked/epics.toon epics`, `toon-schema {workflow.product_dir}/_unhooked/features.toon features`.
3. **Check and render the story map.** Prove the story map passes its gates and write the readable file.
   Gates `cmd-exit-0 hx plan check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-story-map/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-story-map.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
