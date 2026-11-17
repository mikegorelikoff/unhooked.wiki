# `hx-bug-hunt`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Build and review

## What it does

Finds concrete defects in code and tests where the source and a test or a run can prove them, and records them as typed findings. It does NOT list missing requirements, speculative scenarios or style comments.

## When to use it

**Use it when** code has changed and evidence (source plus a test or a run) is available.

**Example** Confirm a failing resume test with a test run and link the defect to the changed code.

## Start

```sh
hx start .agents/skills/hx-bug-hunt
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "hunt bugs"`.

## Inputs and outputs

- Input `diff` (working-tree diff, required).
- Output `bug-findings` (toon).

## Steps and gates

1. **Read the change.** Know exactly what changed.
2. **Find defects with evidence.** Find what is broken and prove it.
3. **Record the findings.** Make the defects visible to the quality gate.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-bug-hunt/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-bug-hunt.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
