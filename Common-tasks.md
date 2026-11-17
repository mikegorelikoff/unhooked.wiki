# Common tasks

Use these recipes from the Git repository that holds the run. The [CLI quick reference](CLI-quick-reference) lists other commands and IDs.

## Set up an existing project

```sh
hx init --dry-run
hx init
hx doctor
```

Review the preview. Choose the agent that will open this repository. If your team already has a preset, use its choices consistently. Keep project instructions outside the managed block in `AGENTS.md`. For an existing `CLAUDE.md`, see the [managed import](Install-and-connect-agents#where-each-agent-reads-instructions).

## Resume a run or answer a question

When you reopen the same repository or start a fresh agent session, run `hx status` to see what's active. Then `hx resume` prints the current step.

For a practice run, start the tour in a scratch project and simulate a pause:

```sh
hx start .agents/skills/hx-tour
hx ask "Can we continue the tour?"
hx status
hx reply C --text "Yes, continue the tour"
hx resume
```

Status shows a halted step before the reply. After the reply, resume prints step 1 again. The step advances when its work is ready and you run `hx done`. A run question is separate from a spec's blocking question, which is answered with `hx artifact answer`.

## Unblock a failed gate

1. Run `hx status` and `hx resume` in the repository with the blocked run.
2. Read the failing check and its IDs from `hx done`. For example, `no-blocking-questions` with `Q-01` points to an open question on the spec.
3. Record the stakeholder's answer on the artifact, then run `hx done` again. The next step appears when the current gates pass.

Try the full [DEMO-42 walkthrough](https://github.com/mikegorelikoff/unhooked/blob/main/docs/getting-started.md#work-a-real-ticket) to reproduce the failure and review handoff. See [Runtime and gates](Runtime-and-gates) for command, traceability and approval gates.

## Share a team setting

Keep shared settings in `.agents/custom/`. Check where a value came from before changing it:

```sh
hx explain .agents/skills/hx-spec workflow.max_repairs
hx activate hx-spec --json --set workflow.max_repairs=4
```

The first command shows the current value and source. The second previews a per-invocation override. To change the team's default, follow the [worked override example](Configuration#try-a-team-override).

## Prepare review or release evidence

- For a spec, start with [hx-spec-review](hx-spec-review) and [hx-test-cases](hx-test-cases). Install them through the full or a custom pack.
- For a diff, use [hx-quality-gate](hx-quality-gate) and [hx-verify](hx-verify), both included in the basic pack, to check the implementation and its traceability.
- Use [QA and evidence](QA-and-evidence) to tie test runs to criteria and the tested commit. Then use [hx-release](hx-release) to read the readiness decision and draft PR bodies. The release skill is in the full pack or can be selected in a custom pack.
