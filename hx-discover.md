# `hx-discover`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Discovery and planning

## What it does

Turns raw requirements into at least two solution options with trade-offs and a prioritised list of stakeholder questions, before any spec is written.

## When to use it

**Use it when** a request is unclear or a business approach is not chosen.

**Example** Compare domain events and polling for import notifications, then list unanswered business questions.

## Start

```sh
hx start .agents/skills/hx-discover
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "discover the requirements"`.

## Inputs and outputs

- Input `request` (text, required).
- Output `discovery-notes` (md).

## Steps and gates

1. **Frame the problem.** Restate the request, the actors and the goal so the person can confirm.
2. **Compare the options.** Propose at least `workflow.min_options` different ways to solve the problem.
3. **List the stakeholder questions.** Write what must be asked, to whom, and why it matters.
   Gates `file-exists {workflow.output_path}/{workflow.output_file}`, `no-placeholders {workflow.output_path}/{workflow.output_file}`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-discover/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-discover.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
