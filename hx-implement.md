# `hx-implement`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Build and review

## What it does

Implements an approved spec task by task, with tests, only while the scope approval is current.

## When to use it

**Use it when** a spec is approved and code must change.

**Example** Implement the approved retry behavior and its tests within the approved scope.

## Start

```sh
hx start .agents/skills/hx-implement
```

Run from the root of a project initialized with `hx init`. The basic and full packs include this skill. You can also choose it in a custom pack.

To preview how a short request routes, run `hx route "implement"`.

**Related prerequisites** [`hx-spec`](hx-spec).

## Practical handoff

Start from a reviewed and approved spec with tasks. Step 1 lists the intended files and checks and verifies a separate scope approval. Obtain that approval before changing code. The default run uses the sequential code step. The waves step is disabled unless a configuration layer enables it. [Approval and gate behavior](Runtime-and-gates).

When the diff and tests are ready, send them to [hx-quality-gate](hx-quality-gate), then [hx-verify](hx-verify). Commit approval is handled separately by [hx-commit](hx-commit).

## Inputs and outputs

- Input `ticket` (string, required).
- Input `approved_spec` (artifact, required).
- Output `code-change` (diff).

## Steps and gates

1. **Confirm the scope.** Know exactly what you may change, and that the approval is current.
   Gates `approval-current {workflow.scope_target} {workflow.scope_path}`.
2. **Change the code.** Make the change and its tests, task by task.
3. **Run the tasks in waves.** **Disabled by default.** Run independent tasks as parallel waves with fresh context (wave mode; this step is disabled unless a layer enables it).
   Gates `approval-current {workflow.scope_target} {workflow.scope_path}`, `wave-complete all`.
4. **Run the checks.** Prove the change builds and passes, with the approval still current.
   Gates `approval-current {workflow.scope_target} {workflow.scope_path}`, `cmd-exit-0 {workflow.check_cmd}`, `cmd-exit-0 {workflow.test_cmd}`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-implement/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-implement.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
