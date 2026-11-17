# `hx-release`

[Skill reference](Skills) · [Workflow map](Workflow-map) · QA and release

## What it does

Judges release readiness for a ticket across all affected repositories: commits cite the ticket, approvals are current, the quality report passes, integrity holds, CI is green, repositories are ready in the right order, and the pull request bodies are ready. It prints, never publishes.

## When to use it

**Use it when** work is committed and a go or no-go is needed.

**Example** Check whether the service and client can merge in the required order and prepare their PR text.

## Start

```sh
hx start .agents/skills/hx-release
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "check release readiness"`.

**Related prerequisites** [`hx-commit`](hx-commit), [`hx-verify`](hx-verify).

## Inputs and outputs

- Input `ticket` (string, required).
- Output `release-readiness` (chat).

## Steps and gates

1. **Collect the evidence.** Run every check once and keep the output.
2. **Judge the readiness.** Turn the evidence into a go or no-go.
3. **Print the report and the PR bodies.** Give the person everything they need to decide.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-release/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-release.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
