# `hx-quality-gate`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Build and review

## What it does

Reviews a finished diff against the repository's own patterns, records typed findings, fixes only safe local ones and writes a report.

## When to use it

**Use it when** an implementation diff is finished and before verify.

**Example** Review the finished diff against the repository's patterns and record any findings.

## Start

```sh
hx start .agents/skills/hx-quality-gate
```

Run from the root of a project initialized with `hx init`. The basic and full packs include this skill. You can also choose it in a custom pack.

To preview how a short request routes, run `hx route "quality gate"`.

**Related prerequisites** [`hx-implement`](hx-implement).

## Inputs and outputs

- Input `diff` (working-tree diff, required).
- Output `quality-report` (md).

## Steps and gates

1. **Read the diff.** Understand what changed and what the repository does elsewhere.
2. **Record typed findings.** List every finding with a type and a severity, then fix only the safe ones.
3. **Write the report.** Leave a current report and green checks.
   Gates `quality-report-current {workflow.report_path}`, `cmd-exit-0 {workflow.lint_cmd}`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-quality-gate/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-quality-gate.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
