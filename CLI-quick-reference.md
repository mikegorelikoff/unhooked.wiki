# CLI quick reference

Run these from the project root unless a command's help says otherwise. Replace example IDs with those printed by your own run. Use `hx --help` or `hx <command> --help` to see the options in your installed version.

## Install and inspect

| I want to… | Command | Result |
| --- | --- | --- |
| Preview project setup | `hx init --dry-run` | Lists what setup would change. |
| Install the pack | `hx init` | Installs selected skills and configures selected agents. |
| Check my setup | `hx doctor` | Reports installed files, links, hooks and PATH issues. |
| Validate the pack and flows | `hx validate` | Checks installed definitions and flow structure. |
| Inspect a default | `hx explain .agents/skills/hx-spec workflow.max_repairs` | Shows the value and its source. |

## Run a skill

| I want to… | Command | Result |
| --- | --- | --- |
| Find a matching skill | `hx route "spec this ticket DEMO-42"` | Prints a match or explains why a route is missing or ambiguous. |
| Start a named skill | `hx start .agents/skills/hx-spec --set workflow.ticket=DEMO-42` | Creates a run and prints the first step. |
| Find the current step | `hx status` | Prints the active run and its state. |
| Restore its instructions | `hx resume` | Renders the current step again. |
| Advance | `hx done` | Evaluates gates and advances, or identifies the failure. |
| Pause for input | `hx ask "Which option should we use?"` | Records a question and halts a guided run. |
| Answer and continue | `hx reply C --text "Use the existing API"` | Records the answer and resumes the current step. |

Use `hx status --run <skill-run-id>` to inspect a particular run, including a completed one.

## Specs, evidence and flows

| I want to… | Command | Guide |
| --- | --- | --- |
| Create a spec artifact | `hx artifact new --ticket DEMO-42 --slug import-retry` | [Artifacts](Artifacts) |
| Check and render it | `hx artifact check`, then `hx artifact render` | [Artifacts](Artifacts) |
| Inspect QA results | `hx qa report` | [QA and evidence](QA-and-evidence) |
| Validate a graph | `hx flow check delivery` | [Project flows](Project-flows) |
| Explain a transition | `hx flow why <flow-run-id>` | [Project flows](Project-flows) |
| Verify stored records | `hx verify --integrity` | [Runtime and gates](Runtime-and-gates) |

A flow run and its active skill run have separate IDs. Use the **skill run ID** for `hx done --run` and the **flow run ID** for `hx flow next`. [Worked flow](Project-flows#try-a-small-flow)
