# Project flows

A flow connects installed skills in a graph. Each node names a skill. Edges choose the next node from recorded facts such as a gate result, artifact status or approval. The CLI validates the graph before it runs.

| Layer | Location |
| --- | --- |
| Project flow | `.agents/flows/<name>.toon` or a built-in flow such as `delivery` |
| Team changes | `.agents/custom/flow.<name>.toon` |
| User changes | `.agents/custom/flow.<name>.user.toon` |

## Try a small flow

Use a scratch project with the basic or full pack installed and no active skill run. Run `mkdir -p .agents/flows`, then create `.agents/flows/tour-demo.toon`:

```text
schema: unhooked/flow@1
flow:
  id: tour-demo
  start: tour
  nodes[1]{id,skill,enabled}:
    tour,hx-tour,true
  edges[1]{id,from,to,when,priority,enabled}:
    finish,tour,@end,gate:passed,10,true
```

This graph runs one skill. Its `finish` edge takes the flow to `@end` when the child run completes successfully.

```sh
hx flow check tour-demo
hx flow start tour-demo
```

The start output gives you a flow ID. Run `hx flow status` with that ID to see the active child skill run. After reading each tour step, use `hx done --run "$SKILL_ID"` to advance. Set these variables to the IDs from your run:

```sh
FLOW_ID="paste-flow-run-id"
SKILL_ID="paste-child-skill-run-id"
hx flow status "$FLOW_ID"
hx done --run "$SKILL_ID"
hx done --run "$SKILL_ID"
hx done --run "$SKILL_ID"
hx flow next "$FLOW_ID"
hx flow why "$FLOW_ID"
hx flow graph --run "$FLOW_ID" --format mermaid
```

The first three `done` calls complete the tour. `flow next` advances the flow to `@end`. `flow why` should show the recorded fact `gate:passed` as true and `finish` as the winning edge. The graph shows which transition was taken.

## Use a flow for a ticket

`hx flow check delivery` validates the built-in graph. The start command separately checks that its skills are installed. Choose the full pack or a custom pack that includes `hx-discover`, `hx-spec`, `hx-implement` and `hx-verify`, then use `hx flow start delivery --artifact <artifact-id>` with your ticket's artifact ID. Resolve the active skill's inputs and complete it before advancing the flow. Use `hx flow why` when you need to explain a selected route or inspect the recorded facts.

Setting `flow.triggers` on a project flow allows `hx route` to match it. [Workflow map](Workflow-map) distinguishes named flows from the routing and orchestration skills. [hx-improve](hx-improve) shows how to evaluate a change based on repeated failures.

## Improve a skill or flow

Use `hx improve signals` to find evidence of repeated failures. Choose a target file and a project runner that can score the current text and candidate. Run `hx improve propose --file <path> --runner <command>` with your values. The bundled editor can propose step text changes. Supply `--editor <command>` if you are editing a flow, skill description or team layer. The runner evaluates both versions and returns an `unhooked/improvement-score@1` TOON result with the same signal and golden-scenario names each time. Review the resulting proposal and its scores with `hx proposal show <proposal-id>`. Applying it requires a current approval tied to that proposal. [hx-improve skill](hx-improve)
