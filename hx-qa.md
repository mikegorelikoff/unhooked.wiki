# `hx-qa`

[Skill reference](Skills) · [Workflow map](Workflow-map) · QA and release

## What it does

Builds a risk-based QA plan with smoke, regression and exploratory scopes and the evidence each needs.

## When to use it

**Use it when** a release or feature needs a QA plan before sign-off.

**Example** Create smoke, regression and exploratory scopes for the import release.

## Start

```sh
hx start .agents/skills/hx-qa
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "make a qa plan"`.

**Related prerequisites** [`hx-spec`](hx-spec).

## Inputs and outputs

- Input `artifact` (artifact, required).
- Output `qa-plan` (md).

## Steps and gates

1. **Rank the risks.** List what could go wrong, ranked.
2. **Define the scopes.** Split the work into smoke, regression and exploratory.
3. **Save the QA plan.** Write the plan and the signoff criteria.
   Gates `file-exists {workflow.output_path}/{workflow.output_file}`, `no-placeholders {workflow.output_path}/{workflow.output_file}`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-qa/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-qa.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
