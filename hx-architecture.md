# `hx-architecture`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Specification and design

## What it does

Records architecture decisions (ADRs) and components in the spec artifact, each linked to the requirements that drive it, after comparing real options.

## When to use it

**Use it when** a spec needs design decisions before code.

**Example** Compare a database queue with a message broker and record the decision against the spec.

## Start

```sh
hx start .agents/skills/hx-architecture
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "design the architecture"`.

**Related prerequisites** [`hx-spec`](hx-spec).

## Inputs and outputs

- Input `artifact` (artifact, required).
- Output `decisions` (toon).

## Steps and gates

1. **Find the design drivers.** List what forces a design decision.
2. **Compare real options.** For each topic compare at least `workflow.min_options` options.
3. **Record decisions and components.** Write the ADRs and components into the artifact.
   Gates `cmd-exit-0 hx artifact check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-architecture/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-architecture.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
