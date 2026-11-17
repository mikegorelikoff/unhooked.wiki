# Project flows

A flow connects skills in a graph. Each node names a skill. Edges choose the next node from recorded facts such as a gate result, artifact status or approval. The CLI checks the graph before it runs.

| Layer | Location |
| --- | --- |
| Project flow | `.agents/flows/<name>.toon` or a built-in flow such as `delivery` |
| Team changes | `.agents/custom/flow.<name>.toon` |
| User changes | `.agents/custom/flow.<name>.user.toon` |

```sh
hx flow check delivery
hx flow start delivery --artifact <artifact-id>
hx flow status <flow-id>
hx flow next <flow-id>
hx flow why <flow-id>
hx flow graph --run <flow-id> --format mermaid
```

Replace the placeholders with IDs from your project. Install the skills named by the graph. After completing its active skill with `hx done`, use `hx flow next` to evaluate the recorded result. `hx flow why` explains the selected edge. A flow can expose its own trigger phrases through `hx route`.

[Workflow map](Workflow-map) shows a typical sequence. [hx-improve](hx-improve) describes how to collect evidence and evaluate a proposed change to a skill or flow.
