# `hx-verify`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Build and review

## What it does

Verifies a finished implementation against its spec: the checks pass and every MUST requirement is traced to a criterion and test.

## When to use it

**Use it when** the quality gate is done and the work must be proven.

**Example** Run the final checks and trace each MUST requirement to a criterion and test.

## Start

```sh
hx start .agents/skills/hx-verify
```

Run from the root of a project initialized with `hx init`. The basic and full packs include this skill. You can also choose it in a custom pack.

To preview how a short request routes, run `hx route "verify"`.

**Related prerequisites** [`hx-quality-gate`](hx-quality-gate), [`hx-spec`](hx-spec).

## Inputs and outputs

- Input `ticket` (string, required).
- Input `quality_report` (file, required).
- Output `verification-result` (chat).

## Steps and gates

1. **Run the checks.** The project's checks pass on the final diff.
   Gates `quality-report-current {workflow.report_path}`, `cmd-exit-0 {workflow.check_cmd}`, `cmd-exit-0 {workflow.test_cmd}`.
2. **Check traceability.** Every MUST requirement is covered by a criterion and a test.
   Gates `trace-covers-must`.
3. **State the result.** Tell the person exactly what was proven and what was not.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-verify/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-verify.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
