# `hx-commit`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Build and review

## What it does

Writes a Conventional Commit citing the ticket and REQ ids and creates it only after its own approval.

## When to use it

**Use it when** verified work is ready to commit.

**Example** Prepare a Conventional Commit for DEMO-42, including requirement IDs, and wait for commit approval.

## Start

```sh
hx start .agents/skills/hx-commit
```

Run from the root of a project initialized with `hx init`. The basic and full packs include this skill. You can also choose it in a custom pack.

To preview how a short request routes, run `hx route "commit"`.

**Related prerequisites** [`hx-verify`](hx-verify).

## Inputs and outputs

- Input `ticket` (string, required).
- Input `verified_diff` (working-tree diff, required).
- Output `git-commit` (commit).

## Steps and gates

1. **Compose the message.** Write the commit message file.
   Gates `commit-message {workflow.message_file}`.
2. **Get the commit approval.** A second person approves this exact message, separately from the implementation approval.
   Gates `approval-current {workflow.commit_target} {workflow.message_file}`.
3. **Create the commit.** Create exactly one commit with the approved message.
   Gates `cmd-exit-0 git diff --cached --check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-commit/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-commit.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
