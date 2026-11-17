# `hx-tour`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Routing and operations

## What it does

A three-step walkthrough of hx for new users: start, done, resume.

## When to use it

**Use it when** someone is new to hx.

**Example** Start a workflow, name a gate a real skill could use and resume the tutorial in another session.

## Start

```sh
hx start .agents/skills/hx-tour
```

Run from the root of a project initialized with `hx init`. The basic and full packs include this skill. You can also choose it in a custom pack.

To preview how a short request routes, run `hx route "hx tour"`.

## Inputs and outputs

- Input `topic` (string, optional).
- Result is shown in the run. This skill has no declared file artifact.

## Steps and gates

1. **Start.** Say what a run is for.
2. **Gates.** Understand that steps can declare gates.
3. **Resume.** Learn that `hx resume` restores the current step.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-tour/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-tour.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
