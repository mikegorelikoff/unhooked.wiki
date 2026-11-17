# `hx-impact-map`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Discovery and planning

## What it does

Builds initiatives with impact mapping (goal, actor, impact, deliverable), each tied to a key result, with a bet size, in initiatives.toon.

## When to use it

**Use it when** key results exist and the team must choose what to build to move them.

**Example** Link initiatives to the key result for reducing time spent checking imports.

## Start

```sh
hx start .agents/skills/hx-impact-map
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "impact map"`.

## Inputs and outputs

- Input `key_results` (string, optional).
- Input `depth` (string, optional).
- Output `initiatives` (toon).
- Output `readable-initiatives` (md).

## Steps and gates

1. **Find actors and impacts.** For each key result, agree who must change behaviour and how.
2. **Choose deliverables and bets.** Record one initiative per impact, tied to its key result, with a bet size.
   Gates `toon-schema {workflow.product_dir}/_unhooked/initiatives.toon initiatives`.
3. **Check and render the initiatives.** Prove the initiatives passes its gates and write the readable file.
   Gates `cmd-exit-0 hx plan check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-impact-map/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-impact-map.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
