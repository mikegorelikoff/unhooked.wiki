# Runtime and gates

A skill defines work. A run is one execution of that skill in a project. The agent performs the work in its own session. The CLI stores run state and enforces transitions locally.

| Component | Where it runs or lives | What it does |
| --- | --- | --- |
| Agent | Claude Code, Codex or another connected tool | Reads the current step, gathers inputs and performs the requested work. |
| CLI | Terminal or the agent's shell, normally at the repository root | Renders the current step, runs its configured checks and records the result. |
| Run folders and event logs | `.agents/hx/runs/<skill>/<run-id>/` and project records under `.agents/hx/` | Preserve progress, answers, approvals and evidence across agent sessions. |
| Project artifacts | The configured storage and the ticket's artifact folder | Hold requirements, criteria, decisions, tests and rendered documents. |
| Team and user overrides | `.agents/custom/` | Supply parameters, enabled steps and paths without editing bundled skills. |

```sh
hx status
hx resume
hx done
```

`hx done` evaluates the current step's declared gates. A gate can check a file, validate a spec or trace links, run a project's command, require current QA evidence or check a signed approval. A failed gate leaves the active step in place. When a run needs a decision, it can record a question with `hx ask` and continue after an answer through `hx reply`.

The run's `log.toon` records events. Its `state.toon` stores a view derived from those events, which `hx rebuild` can regenerate.

Approval gates bind a review to the fingerprint of a specific file or artifact. If the content changes, the approval can go stale. Implementation scope and the commit message can have separate approvals. `hx approval status` shows requests and grants. `hx verify --integrity` checks the record.

The preview stores its state locally. A selected connector can use configured services for storage or metrics. Telemetry export is opt-in. A coding agent can still use its own provider independently of these CLI settings.
