# `hx-orchestrate`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Routing and operations

## What it does

Leads one ticket through every phase in order, starting exactly one skill per phase and stopping at each approval.

## When to use it

**Use it when** the person wants a feature taken from spec to commit under gates.

**Example** Find the next unfinished phase for DEMO-42 and start that phase.

## Start

```sh
hx start .agents/skills/hx-orchestrate
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "orchestrate the feature"`.

**Related prerequisites** [`hx-flow`](hx-flow), [`hx-spec`](hx-spec), [`hx-implement`](hx-implement), [`hx-quality-gate`](hx-quality-gate), [`hx-verify`](hx-verify), [`hx-commit`](hx-commit).

## Inputs and outputs

- Input `ticket` (string, required).
- Output `phase-report` (chat).

## Steps and gates

1. **Assess the state.** Decide which phase is next from the files hx keeps, not from memory.
2. **Start the next phase.** Start exactly the skill of the NEXT phase and hand control to it.
3. **Report the position.** Tell the person where the ticket stands and what happens next.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-orchestrate/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-orchestrate.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
