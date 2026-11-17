# `hx-prioritize`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Discovery and planning

## What it does

Prioritises the stories with WSJF, RICE, MoSCoW or Kano: the agent proposes inputs, hx computes the scores and ranks backlog.toon, and a rank that does not follow the scores fails the check.

## When to use it

**Use it when** stories exist and their order must be decided objectively.

**Example** Rank three import stories with RICE after agreeing on the inputs.

## Start

```sh
hx start .agents/skills/hx-prioritize
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "prioritize the backlog"`.

## Inputs and outputs

- Input `method` (string, optional).
- Input `depth` (string, optional).
- Output `backlog` (toon).
- Output `readable-backlog` (md).

## Steps and gates

1. **Choose the method.** Fix the prioritisation method of the backlog.
2. **Propose the inputs.** Propose the method's inputs for every story, get the person's confirmation, and let hx compute.
   Gates `toon-schema {workflow.product_dir}/_unhooked/backlog.toon backlog`.
3. **Check and render the backlog.** Prove the backlog passes its gates and write the readable file.
   Gates `cmd-exit-0 hx plan check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-prioritize/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-prioritize.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
