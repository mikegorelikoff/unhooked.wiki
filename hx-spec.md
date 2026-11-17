# `hx-spec`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Specification and design

## What it does

Turns a ticket or feature request into a checked spec artifact: requirements, acceptance criteria, scenarios, no blocking questions, submitted for review.

## When to use it

**Use it when** a ticket needs a spec before code is written.

**Example** Turn DEMO-42 into a spec for retrying an import without creating duplicate jobs.

## Start

```sh
hx start .agents/skills/hx-spec
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "write spec"`.

## Inputs and outputs

- Input `ticket` (string, required).
- Input `request` (text, required).
- Output `spec-artifact` (toon).
- Output `readable-spec` (md).

## Steps and gates

1. **Gather the ticket.** Create the artifact and record every requirement the ticket states.
2. **Settle open questions.** No blocking question stays open.
   Gates `no-blocking-questions`.
3. **Check the artifact.** The artifact passes its checks and gates.
   Gates `ac-has-scenario`, `cmd-exit-0 hx artifact check`.
4. **Submit for review.** Freeze the draft so a second person can review and approve it.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-spec/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-spec.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
