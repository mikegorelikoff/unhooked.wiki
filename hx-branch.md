# `hx-branch`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Build and review

## What it does

Creates the working branch for one ticket in every repository the ticket touches, from the right base, and checks that each branch matches the ticket and the spec.

## When to use it

**Use it when** a task is about to be implemented, in one repository or several.

**Example** Set up a branch for DEMO-42 in the service and client repositories named by the spec.

## Start

```sh
hx start .agents/skills/hx-branch
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "create the branch"`.

## Inputs and outputs

- Input `ticket` (string, required).
- Output `branch` (git-ref).

## Steps and gates

1. **Inspect the repositories.** Know where every repository is before creating anything.
2. **Create or switch to the branches.** End on the task branch in every chosen repository.
   Gates `cmd-exit-0 git rev-parse --verify {workflow.branch_prefix}/{workflow.ticket}-{workflow.branch_slug}`.
3. **Check the branches against the spec.** Make sure branches, ticket and artifact agree in every repository.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-branch/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-branch.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
