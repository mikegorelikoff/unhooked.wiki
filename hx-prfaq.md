# `hx-prfaq`

[Skill reference](Skills) · [Workflow map](Workflow-map) · Discovery and planning

## What it does

Writes the product vision as an Amazon-style PRFAQ: all eight press-release fields, at least three external and three internal FAQ entries, and non-goals, then renders prfaq.

## When to use it

**Use it when** an idea has been explored and the team needs a shared vision.

**Example** Draft the vision for an import notification feature and answer the customer and internal FAQs.

## Start

```sh
hx start .agents/skills/hx-prfaq
```

Run from the root of a project initialized with `hx init`. Install the full pack or choose this skill in a custom pack.

To preview how a short request routes, run `hx route "write the vision"`.

## Inputs and outputs

- Input `audience` (string, optional).
- Input `depth` (string, optional).
- Output `vision` (toon).
- Output `readable-prfaq` (md).

## Steps and gates

1. **Write the press release.** Fill all eight press-release fields from the idea and the opportunity tree.
   Gates `toon-schema {workflow.product_dir}/_unhooked/vision.toon vision`.
2. **Write the FAQ and non-goals.** Record at least three external and three internal FAQ entries and the non-goals.
   Gates `toon-schema {workflow.product_dir}/_unhooked/vision.toon vision`.
3. **Check and render the vision.** Prove the vision passes its gates and write the readable file.
   Gates `cmd-exit-0 hx plan check`.

## Where it runs and how to customize it

The installed definition is `.agents/skills/hx-prfaq/SKILL.md`. Run state lives under `.agents/hx/`. Review the current output with `hx status` or `hx resume`.

Project overrides go in `.agents/custom/hx-prfaq.toon`. Use a `.user.toon` override for personal settings. See [Configuration](Configuration).
