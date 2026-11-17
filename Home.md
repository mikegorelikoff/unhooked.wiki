<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mikegorelikoff/unhooked/main/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/mikegorelikoff/unhooked/main/assets/banner-light.svg" width="960" alt="unhooked">
  </picture>
  <p><strong>Start a workflow, check each step and pick up the run in a new session.</strong></p>
  <p><a href="Install-and-connect-agents">Install and connect agents</a> · <a href="First-workflow">Take the tour</a> · <a href="Skills">Find a skill</a></p>
</div>

## Start here

| Step | What you will do | Guide |
| --- | --- | --- |
| **1. Set up a project** | Install `hx`, preview project changes, then connect Claude Code, Codex or another agent. | [Install and connect agents](Install-and-connect-agents) |
| **2. Run and resume** | Start the three-step tour, advance one step at a time and resume in the same repository. | [First workflow](First-workflow) |
| **3. Work a real ticket** | Turn a retry bug into a spec, see a blocking question stop advancement and submit the result for review. | [Worked ticket](https://github.com/mikegorelikoff/unhooked/blob/main/docs/getting-started.md#work-a-real-ticket) |

## Find the right path

| If you have… | Use this |
| --- | --- |
| An idea, a ticket, an approved spec or a diff | [Workflow map](Workflow-map) |
| An active run you need to resume or unblock | [Common tasks](Common-tasks#resume-a-run-or-answer-a-question) |
| A skill name and a question about its checks or outputs | [40-skill reference](Skills) |
| A command you want to run or an ID you need to inspect | [CLI quick reference](CLI-quick-reference) |
| A team change to make to steps or defaults | [Configuration](Configuration) |
| A failing install, missing hook or route that does not match | [Troubleshooting](Troubleshooting) |

## Understand the moving parts

The agent performs the work in its own session. The CLI reads the installed skill, loads the current step and checks declared gates when you run `hx done`. The Git project holds the state that makes `hx resume` independent of a chat.

- [Runtime and gates](Runtime-and-gates) explains who runs what and why a step stays blocked.
- [Artifacts](Artifacts) shows where specs, criteria and review snapshots are written.
- [QA and evidence](QA-and-evidence) explains what ties a test result to a ticket and revision.
- [Project flows](Project-flows) shows how a team connects skills with recorded conditions.

This Wiki covers the [public preview](https://github.com/mikegorelikoff/unhooked/releases/tag/v0.1.0-preview.1). The install guide has the current platform and package information.
