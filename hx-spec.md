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

Run from the root of a project initialized with `hx init`. The basic and full packs include this skill. You can also choose it in a custom pack.

To preview how a short request routes, run `hx route "write spec"`.

## Practical handoff

For a ticket with a known ID, use `hx start .agents/skills/hx-spec --set workflow.ticket=DEMO-42`. The run records requirements, criteria and scenarios in the ticket artifact. An open blocking question must be answered before step 2 ends. [Run the full DEMO-42 example](https://github.com/mikegorelikoff/unhooked/blob/main/docs/getting-started.md#work-a-real-ticket).

After submission, use [hx-spec-review](hx-spec-review) to look for gaps and [hx-test-cases](hx-test-cases) to plan tests. These two skills require the full or a custom pack.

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
