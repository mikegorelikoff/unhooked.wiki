# Troubleshooting

| Symptom | Check |
| --- | --- |
| Agent cannot find `hx` | Run `hx --version` in the shell that launches the agent and check its `PATH`. |
| Agent cannot find a skill | Check `.agents/skills/<name>/SKILL.md` and use `hx init` to choose the full pack, or add the skill in a custom selection. |
| Claude Code links or hooks are missing | Run `hx doctor` and use the fix it reports. `hx sync` refreshes generated files when the sources change. |
| `hx done` leaves the current step active | Read the failing gate. Resolve the missing input, failed command or stale approval before retrying. |
| A new session lost its place | Open the same Git repository and run `hx status` and `hx resume`. |
| `hx route` finds no skill or returns a tie | Use a phrase from the [skill reference](Skills) or start the named skill directly. |
| An edited pack behaves unexpectedly | Run `hx validate` and inspect effective values with `hx activate <skill> --json`. |

[hx-doctor](hx-doctor) includes an agent workflow for diagnosing setup. [Configuration](Configuration) shows where to put lasting overrides.

For a real gate failure, follow [Common tasks](Common-tasks#unblock-a-failed-gate). If a run only needs a person's answer, follow [the resume example](Common-tasks#resume-a-run-or-answer-a-question).
