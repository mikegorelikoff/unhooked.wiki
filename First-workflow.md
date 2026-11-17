# First workflow

Use a scratch Git repository with the CLI on your `PATH`.

```sh
mkdir hx-demo
cd hx-demo
git init
hx init
hx doctor
hx start .agents/skills/hx-tour
```

Choose the basic or full pack in the wizard and review the files it will write. The first step explains what a run is for. If you are using an agent, tell it: “Continue the active hx-tour run with hx resume.”

## Advance and resume

1. At step 1, describe what you want the run to accomplish. Run `hx done` to reach step 2, about gates.
2. At step 2, name a gate a real skill could use, such as `file-exists`. The tour has no automated gate. This step introduces what a gate would do in a real workflow. Run `hx done` to reach step 3.
3. At step 3, run `hx resume` from the same repository. If you open a new terminal, put the install directory on its `PATH` and return to the repository first. `hx resume` should show step 3 again. Run `hx done` and look for the run completion message.

## Inspect the run

| Command | What you should see |
| --- | --- |
| `hx status` | The active run and step. After the tour completes, it reports no active run. Use `hx status --run <run-id>` to inspect the completed run. |
| `hx done` | The next step after its checks pass, or a report that identifies the failed gate. |
| `hx resume` | The current step again. Try it from a new terminal in the same repository. |
| `hx route "spec this ticket DEMO-42"` | The matching skill name `hx-spec` when the basic or full pack is installed. This only previews routing. |

Open [hx-tour](hx-tour) for the three steps, or use the [Workflow map](Workflow-map) to choose a real task. Understand where the result is recorded in [Runtime and gates](Runtime-and-gates).
