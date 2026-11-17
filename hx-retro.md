# `hx-retro`

[Skill reference](Skills) · [Workflow map](Workflow-map) · QA and release

## What it does

Runs a retrospective from evidence: telemetry, findings, approvals and git history show what went well and what hurt, the team adds context, and at most three owned actions are written down.

## When to use it

**Use it when** a ticket, sprint or release is finished.

**Example** Review what delayed a completed sprint and record a small set of owned follow-up actions.

## Start

```sh
hx start .agents/skills/hx-retro
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "run a retro"`.

## Inputs and outputs

- Input `period` (string, optional).
- Output `retro` (md).

## Steps and gates

1. **Collect the evidence.** Facts first.
2. **Collect the team's view.** Add what the numbers cannot show.
3. **Write the actions.** At most `workflow.max_actions` actions, each owned and dated.
   Gates `file-exists {workflow.output_path}/{workflow.output_file}`, `no-placeholders {workflow.output_path}/{workflow.output_file}`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-retro/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-retro.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
