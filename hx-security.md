# `hx-security`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Build and review

## What it does

Reviews a diff or a spec for security problems: injection, authentication and authorization gaps, secret exposure, unsafe input handling and risky dependencies, and records threats and findings. It does NOT look for general defects (hx-bug-hunt) or style.

## When to use it

**Use it when** changes touch trust boundaries or before a release.

**Example** Review how the import endpoint checks ownership and handles access to an uploaded file.

## Start

```sh
hx start .agents/skills/hx-security
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "security review"`.

## Inputs and outputs

- Input `scope` (string, required).
- Output `security-findings` (toon).

## Steps and gates

1. **Map the attack surface.** List where untrusted data enters and what it can reach.
2. **Check the categories.** Check each category against the surface.
3. **Record threats and findings.** Make the problems visible.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-security/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-security.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
