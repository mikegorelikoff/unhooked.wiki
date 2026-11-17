# `hx-skill-eval`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Routing and operations

## What it does

Measures how well a skill works: runs the contract check, scores how reliably its trigger phrases route to it (precision and recall) and, when a runner is configured, compares pass rates with and without the skill.

## When to use it

**Use it when** you wrote or changed a skill and want evidence that it works.

**Example** Check whether a revised spec skill description matches real requests and misses unrelated ones.

## Start

```sh
hx start .agents/skills/hx-skill-eval
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "evaluate a skill"`.

## Inputs and outputs

- Input `skill` (string, required).
- Output `eval-report` (chat).

## Steps and gates

1. **Pick the skill and check its contract.** Fix which skill is evaluated and prove it follows the skill contract before measuring anything.
2. **Run the evals.** Run `hx eval` once and keep its numbers exactly as printed.
3. **Report the numbers and the misses.** Tell the person what the numbers mean and what to change, without changing anything yourself.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-skill-eval/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-skill-eval.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
