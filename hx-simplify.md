# `hx-simplify`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Build and review

## What it does

Simplifies and cleans code without changing behaviour: removes dead code and duplication, flattens nesting, clarifies names, with the checks green before and after.

## When to use it

**Use it when** working code is harder to read than it needs to be.

**Example** Remove duplicated test fixture setup while keeping the before-and-after test suite green.

## Start

```sh
hx start .agents/skills/hx-simplify
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "simplify the code"`.

**Related prerequisites** [`hx-implement`](hx-implement).

## Inputs and outputs

- Input `paths` (string, required).
- Output `simplified-code` (diff).

## Steps and gates

1. **Prove the starting point.** Know that everything is green before you touch it.
   Gates `cmd-exit-0 {workflow.check_cmd}`, `cmd-exit-0 {workflow.test_cmd}`.
2. **Make the cleanups.** Apply at most `workflow.max_changes` small cleanups, each proven.
3. **Prove nothing changed.** Show the checks are green and the diff is only cleanup.
   Gates `cmd-exit-0 {workflow.check_cmd}`, `cmd-exit-0 {workflow.test_cmd}`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-simplify/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-simplify.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
