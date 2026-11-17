# Workflow map

Enter at the stage that matches the evidence you already have. The arrows show typical handoffs. A scoped ticket can start with its specification, and an existing diff can start at review.

```mermaid
flowchart LR
    A["Explore and plan"] --> B["Specify and design"]
    B --> C["Implement"]
    C --> D["Review and verify"]
    D --> E["Prepare release"]
```

## Choose your starting point

| You already have | Start with | Continue when |
| --- | --- | --- |
| A rough idea | [hx-idea](hx-idea), then [hx-opportunity](hx-opportunity) | You have an idea card and evidence or hypotheses about the user problem. Continue to [planning skills](Skills#discovery-and-planning). |
| An unclear request | [hx-discover](hx-discover) | Stakeholders can choose between real options and answer the gaps. Bring that decision into [hx-spec](hx-spec). |
| A ticket with an expected outcome | [hx-spec](hx-spec) | The requirements have criteria and scenarios and the spec is submitted. Review it with [hx-spec-review](hx-spec-review). |
| An approved spec | [hx-implement](hx-implement) | Scope approval is current and a tested diff exists. Hand the diff to [hx-quality-gate](hx-quality-gate) or [hx-code-review](hx-code-review). |
| A diff and a spec | [hx-quality-gate](hx-quality-gate), then [hx-verify](hx-verify) | Findings are resolved and each required behavior has verification evidence. Get separate approval for [hx-commit](hx-commit). |
| Committed work with release evidence | [hx-release](hx-release) | The readiness report states which checks passed and provides draft PR bodies. |
| Evidence of repeated friction | [hx-coach](hx-coach), [hx-retro](hx-retro) or [hx-improve](hx-improve) | The team has a concrete next action or a reviewed improvement proposal. |
| A recurring team workflow | [Project flows](Project-flows) | A named graph passes validation and its required skill pack is installed. |

## Choose how to start it

| Mechanism | What happens |
| --- | --- |
| `hx route "spec this ticket DEMO-42"` | Prints which installed skill or named flow matches. It does not start work. |
| [hx-flow](hx-flow) | Takes a request, resolves the route and starts the selected skill or flow. |
| [hx-orchestrate](hx-orchestrate) | Reads the state of a ticket, starts its next phase and reports the handoff. |
| `hx flow start` | Starts a named graph. Complete the active skill and use `hx flow next` to evaluate its outgoing guard. |

Use [hx-blind-cases](hx-blind-cases) for missing spec coverage, [hx-edge-cases](hx-edge-cases) for extremes of specified behavior, and [hx-bug-hunt](hx-bug-hunt) for confirmed code defects.

[All skills](Skills) · [Common tasks](Common-tasks) · [CLI quick reference](CLI-quick-reference)
