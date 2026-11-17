# `hx-decompose`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Discovery and planning

## What it does

Decomposes features into stories worded in the project's configured requirements and criteria standards, with acceptance criteria, estimate, layers and release line, and checks INVEST, vertical slicing and size.

## When to use it

**Use it when** a story map exists and the work must be broken into stories that fit a sprint.

**Example** Break the import notifications feature into stories with criteria under the team's profile.

## Start

```sh
hx start .agents/skills/hx-decompose
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "decompose into stories"`.

## Inputs and outputs

- Input `feature` (string, optional).
- Input `depth` (string, optional).
- Output `stories` (toon).
- Output `readable-stories` (md).

## Steps and gates

1. **Follow the profile.** Know the delivery profile and depth in force, and under `shape-up` write the shaped pitch, which replaces the backlog.
2. **Write the stories.** Write at least one story per feature, in the configured requirements standard, each on an activity and a release line.
   Gates `toon-schema {workflow.product_dir}/_unhooked/stories.toon stories`.
3. **Write the acceptance criteria.** Give every story at least one acceptance criterion in the configured criteria standard.
   Gates `toon-schema {workflow.product_dir}/_unhooked/stories.toon stories`.
4. **Check and render the stories.** Prove the stories passes its gates and write the readable file.
   Gates `cmd-exit-0 hx plan check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-decompose/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-decompose.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
