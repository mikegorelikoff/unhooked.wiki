# `hx-code-review`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Build and review

## What it does

Reviews a diff against the spec, the tests and the contracts: does the change do what the requirements say, is each requirement covered by a test, and are contracts untouched or versioned. It does NOT check the repository's own patterns (hx-quality-gate) and does NOT hunt defects without a spec link (hx-bug-hunt).

## When to use it

**Use it when** a change needs a spec-based verdict before it is merged.

**Example** Review the retry diff against the acceptance criteria and the existing API contract.

## Start

```sh
hx start .agents/skills/hx-code-review
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "code review"`.

**Related prerequisites** [`hx-spec`](hx-spec), [`hx-implement`](hx-implement).

## Inputs and outputs

- Input `diff` (working-tree diff, required).
- Output `review-verdict` (chat).

## Steps and gates

1. **Gather the diff and the spec.** Know the change and what it must satisfy.
2. **Check it against spec, tests and contracts.** Find where the change and the spec disagree.
3. **Record findings and give the verdict.** Make the review usable and say where it stands.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-code-review/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-code-review.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
