# `hx-test-gen`

[Skill reference](Skills) · [Workflow map](Workflow-map) · QA and release

## What it does

Generates a test for an uncovered criterion and filters it with real build, repeat and mutation checks.

## When to use it

**Use it when** the project has a generation adapter and a current surviving mutant.

**Example** Try a generated test for a criterion whose retry-timeout mutation survived.

## Start

```sh
hx start .agents/skills/hx-test-gen
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "generate a test for a criterion"`.

**Related prerequisites** [`hx-spec`](hx-spec).

## Practical handoff

Set up a generator with the project's build, test and mutation commands and select a currently surviving mutant. The skill records a candidate as evidence when the checks pass. Bring that evidence to normal implementation and test planning. [Adapter and evidence setup](QA-and-evidence#test-generation-adapters).

## Inputs and outputs

- Input `artifact` (artifact, required).
- Output `qa-evidence` (toon).

## Steps and gates

1. **Evaluate the candidate test.** Evaluate a generated test for an uncovered criterion and report the recorded result.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-test-gen/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-test-gen.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
