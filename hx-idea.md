# `hx-idea`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Discovery and planning

## What it does

Turns a one-sentence idea into a checked idea card (idea.toon) after at most five questions, with the author and id set by hx.

## When to use it

**Use it when** a person has a new product idea that is not yet written down.

**Example** Capture an idea for notifying a team when an import has finished.

## Start

```sh
hx start .agents/skills/hx-idea
```

Run from the root of a project initialized with `hx init`. The basic and full packs include this skill. You can also choose it in a custom pack.

To preview how a short request routes, run `hx route "capture an idea"`.

## Inputs and outputs

- Input `idea` (text, required).
- Input `depth` (string, optional).
- Output `idea-card` (toon).
- Output `readable-idea` (md).

## Steps and gates

1. **Capture the idea.** Write the idea in the author's own words as `IDEA-001`.
   Gates `toon-schema {workflow.product_dir}/_unhooked/idea.toon idea`.
2. **Ask the idea questions.** Ask exactly the questions hx lists for the depth, and record each answer.
   Gates `toon-schema {workflow.product_dir}/_unhooked/idea.toon idea`.
3. **Check and render the idea.** Prove the idea card passes its gates and write the readable card.
   Gates `cmd-exit-0 hx plan check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-idea/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-idea.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
