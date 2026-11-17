# `hx-sprint-plan`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Discovery and planning

## What it does

Plans a sprint: hx checks the Definition of Ready of every story, builds sprints/S-NN.toon with a Sprint Goal from the capacity of people and agents and the velocity in telemetry, records verification evidence, checks the Definition of Done and closes the sprint.

## When to use it

**Use it when** ranked, estimated stories exist and the next sprint must be planned or finished.

**Example** Plan a sprint from estimated, ready stories and record evidence before closing it.

## Start

```sh
hx start .agents/skills/hx-sprint-plan
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "plan the sprint"`.

## Inputs and outputs

- Input `goal` (string, required).
- Input `members` (string, required).
- Input `velocity` (integer, optional).
- Output `sprint` (toon).
- Output `readable-sprint` (md).

## Steps and gates

1. **Check the Definition of Ready.** Know which stories pass the Definition of Ready and fix or route the ones that do not.
2. **Plan the sprint.** Write `sprints/S-NN.toon` with a Sprint Goal, committed points within the limit, and only stories that pass the Definition of Ready.
3. **Verify, mark done and close.** Record evidence for the criteria of the work that is finished, mark stories done through the Definition of Done, and close the sprint when the person says it is over.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-sprint-plan/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-sprint-plan.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
