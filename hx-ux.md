# `hx-ux`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Specification and design

## What it does

Describes the user flows and the states of every screen (empty, loading, error, partial, success) for a spec, including accessibility notes.

## When to use it

**Use it when** a spec has user-facing behaviour that needs a flow before code.

**Example** Describe the empty, loading, error, partial and success states of the import history screen.

## Start

```sh
hx start .agents/skills/hx-ux
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "design the ux flow"`.

**Related prerequisites** [`hx-spec`](hx-spec).

## Inputs and outputs

- Input `artifact` (artifact, required).
- Output `ux` (md).

## Steps and gates

1. **List the flows.** Find every user goal in the spec and the path to it.
2. **Describe the states.** For every screen in the flows give every state.
3. **Save the UX file.** Write the file and tell the person.
   Gates `file-exists {workflow.output_path}/{workflow.output_file}`, `no-placeholders {workflow.output_path}/{workflow.output_file}`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-ux/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-ux.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
