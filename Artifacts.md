# Artifacts

An artifact is the structured record for a ticket. Requirements, acceptance criteria and scenarios live in versioned TOON files. Human-readable Markdown or HTML is rendered from those records. A ticket can also carry decisions, risks, tasks, findings and test cases.

Use [hx-spec](hx-spec) when a ticket needs a specification. [hx-spec-review](hx-spec-review) looks for missing rules and unclear criteria. [hx-architecture](hx-architecture) records decisions against requirements. [hx-test-cases](hx-test-cases) gives criteria runnable or manual cases.

```sh
hx artifact new --ticket DEMO-42 --slug import-retry
hx artifact check
hx artifact render
```

Run these in an initialized repository. `hx artifact new` reports where it created the artifact. If there are several artifacts, select the target with the command's `--artifact` option. A rendered document is for reading and review. Update the underlying records using artifact commands so the IDs and trace links stay intact.

For release evidence, follow [QA and evidence](QA-and-evidence).

## See a blocked artifact advance

In the [worked DEMO-42 spec](https://github.com/mikegorelikoff/unhooked/blob/main/docs/getting-started.md#work-a-real-ticket), an unanswered question holds step 2 in place. After the answer is recorded, a named criterion gets a scenario and the spec is submitted to a reviewer. The example shows the exact commands and where to find the rendered spec and review snapshot.
