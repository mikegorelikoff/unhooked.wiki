# `hx-doctor`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Routing and operations

## What it does

Checks the health of the hx install, links, AGENTS.md block, configs, skills and record integrity, and applies only the fixes hx itself prints.

## When to use it

**Use it when** something about hx looks broken or after an update.

**Example** Find why an agent can no longer see an installed skill after a pack update.

## Start

```sh
hx start .agents/skills/hx-doctor
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "check my hx install"`.

## Inputs and outputs

- Input `scope` (string, optional).
- Output `health-report` (chat).

## Steps and gates

1. **Run the checks.** Collect every check result.
2. **Apply the printed fixes.** Run the fix commands hx printed, one at a time, and nothing else.
3. **Report the health.** Say what is healthy and what is not.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-doctor/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-doctor.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
