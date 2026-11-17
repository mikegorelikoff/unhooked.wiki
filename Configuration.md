# Configuration

Bundled defaults live next to the skill in `customize.toon`. Put shared changes in `.agents/custom/` so updates can refresh the bundled pack.

| Layer | Example | Who uses it |
| --- | --- | --- |
| Skill defaults | `.agents/skills/hx-spec/customize.toon` | Everyone who installs the pack |
| Team | `.agents/custom/hx-spec.toon` | Anyone working in the repository |
| User | `.agents/custom/hx-spec.user.toon` | The person using that checkout |
| Run | `--set workflow.ticket=DEMO-42` | One invocation |

Later layers override earlier ones. Steps match by ID, so teams can enable, disable or adjust one step without replacing the whole list. Use the skill page to see which steps are enabled by default.

```sh
hx activate hx-spec --json --set workflow.ticket=DEMO-42
hx start .agents/skills/hx-spec --set workflow.ticket=DEMO-42
hx validate
```

`hx activate` shows resolved values, their source layers and unresolved parameters. Start a run when the parameters are ready. Keep the team's installation preset in `.agents/custom/install.toon` in Git. Personal choices are kept separately.

## Try a team override

In a scratch project with the basic or full pack, create `.agents/custom/hx-spec.toon`:

```text
schema: unhooked/customize@1
workflow:
  max_repairs: 2
```

Then inspect the result:

```sh
hx explain .agents/skills/hx-spec workflow.max_repairs
hx activate hx-spec --json --set workflow.max_repairs=4
```

The first command reports `2` from the team file. The second shows `4` in the resolved workflow for that invocation. It leaves the team file as it was. For a personal default, use `.agents/custom/hx-spec.user.toon`.

Use [Project flows](Project-flows) to configure transitions across skills or [Troubleshooting](Troubleshooting) to repair an installation.
