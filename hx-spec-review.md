# `hx-spec-review`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Specification and design

## What it does

Reviews a spec artifact for planning gaps: missing actors, missing business rules, untestable or vague criteria, unclear scope and ambiguity that would block design.

## When to use it

**Use it when** a spec exists and needs a gap check before design or code.

**Example** Find missing retry rules or acceptance criteria that cannot be tested in DEMO-42.

## Start

```sh
hx start .agents/skills/hx-spec-review
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "review the spec"`.

## Inputs and outputs

- Input `artifact` (artifact, required).
- Output `spec-gaps` (toon).

## Steps and gates

1. **Load the spec.** Read the whole spec before judging.
2. **Find the gaps.** Check five things and cite the text for each gap.
3. **Record the gaps.** Put each gap where the team will see it.
   Gates `cmd-exit-0 hx artifact check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-spec-review/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-spec-review.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
