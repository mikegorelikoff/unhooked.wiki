# `hx-constitution`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Specification and design

## What it does

Writes the project's immutable principles, gets them approved by a second person, and checks any plan or spec against them.

## When to use it

**Use it when** a project needs rules that every plan must respect.

**Example** Write checkable project principles for audit events and verify that a planned change respects them.

## Start

```sh
hx start .agents/skills/hx-constitution
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "write the constitution"`.

## Inputs and outputs

- Input `principles` (text, optional).
- Output `constitution` (md).

## Steps and gates

1. **Draft the principles.** Write at most `workflow.max_principles` numbered, checkable principles.
   Gates `file-exists {workflow.constitution_path}`, `no-placeholders {workflow.constitution_path}`.
2. **Get the approval.** Two people agree on the principles.
   Gates `approval-current {workflow.constitution_target} {workflow.constitution_path}`.
3. **Check a plan against it.** List which principles a spec or plan violates.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-constitution/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-constitution.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
