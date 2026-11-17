# `hx-opportunity`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Discovery and planning

## What it does

Explores a captured idea into an opportunity solution tree (opportunities, solutions, experiments) and jobs to be done, each opportunity with evidence or a hypothesis mark, and writes opportunities.toon.

## When to use it

**Use it when** an idea exists and the real problems behind it must be explored before goals are set.

**Example** Explore why people repeatedly check the import screen and which experiment could test that need.

## Start

```sh
hx start .agents/skills/hx-opportunity
```

Run from the root of a project initialized with `hx init`. The basic and full packs include this skill. You can also choose it in a custom pack.

To preview how a short request routes, run `hx route "explore the opportunity"`.

## Inputs and outputs

- Input `evidence` (text, optional).
- Input `depth` (string, optional).
- Output `opportunities` (toon).
- Output `readable-opportunities` (md).

## Steps and gates

1. **Gather the problems.** Collect the problems behind the idea together with where each one comes from.
2. **Build the opportunity tree.** Write every confirmed problem as an opportunity, with solutions, experiments and jobs.
   Gates `toon-schema {workflow.product_dir}/_unhooked/opportunities.toon opportunities`.
3. **Check and render the tree.** Prove the tree passes its gates, render it, and mark the idea explored.
   Gates `cmd-exit-0 hx plan check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-opportunity/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-opportunity.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
