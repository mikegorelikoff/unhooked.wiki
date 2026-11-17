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

Choose the full pack in the wizard and review the files it will write. You can run the tour yourself or ask your agent to continue the active `hx-tour` run.

| Command | What you should see |
| --- | --- |
| `hx status` | The active run, its current step and suggested commands. |
| `hx done` | The next step after its checks pass, or a report that identifies the failed gate. |
| `hx resume` | The current step again. Try it from a new terminal in the same repository. |
| `hx route "spec this ticket DEMO-42"` | The matching skill name `hx-spec` when the full pack is installed. This only previews routing. |

Open [hx-tour](hx-tour) for the three steps, or use the [Workflow map](Workflow-map) to choose a real task. Understand where the result is recorded in [Runtime and gates](Runtime-and-gates).
