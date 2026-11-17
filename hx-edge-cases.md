# `hx-edge-cases`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Specification and design

## What it does

Hunts boundary values, timing, ordering and partial failures around behaviour the spec already specifies. It does NOT look for missing actors or whole missing dimensions (hx-blind-cases) and does NOT report confirmed code defects (hx-bug-hunt).

## When to use it

**Use it when** specified behaviour needs its edges explored.

**Example** Explore duplicate requests, zero-length files and a retry arriving just after a timeout.

## Start

```sh
hx start .agents/skills/hx-edge-cases
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "hunt edge cases"`.

**Related prerequisites** [`hx-spec`](hx-spec).

## Inputs and outputs

- Input `artifact` (artifact, required).
- Output `edge-cases` (toon).

## Steps and gates

1. **Read the specified behaviour.** List each behaviour that has inputs, limits, time or order.
2. **Probe the edges.** For each item ask the edge questions.
3. **Record the edges.** Make the edges visible and testable.
   Gates `cmd-exit-0 hx artifact check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-edge-cases/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-edge-cases.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
