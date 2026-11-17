# Install and connect agents

## Install the CLI

The public preview installer requires no GitHub login. It currently ships Apple Silicon and Intel packages. Linux and Windows users with an existing source checkout can use `cargo install --locked --path crates/unhooked-cli` with Rust 1.96 or newer. Public packages for Linux and Windows are pending.

```sh
curl -fsSL https://github.com/mikegorelikoff/unhooked/releases/download/v0.1.0-preview.1/install.sh -o install-unhooked.sh
sh install-unhooked.sh
export PATH="$HOME/.local/bin:$PATH"
hx --version
```

Set `HX_INSTALL_DIR` to choose an installation directory. Put that directory on the `PATH` of the process that launches your agent, so its hooks can find `hx`.

## Set up one repository

Run `hx init --dry-run` to inspect project changes. Then run `hx init` from the repository root. The wizard asks about storage, agents, skill set, render format and telemetry. Select the full pack for all 40 skills. Select a basic or custom pack when the project only needs a subset.

| Project path | What goes there |
| --- | --- |
| `AGENTS.md` | Project instructions with one managed block from `hx`. Keep team instructions outside that block. |
| `.agents/skills/hx-*/` | The installed skill entry point, step files and defaults. |
| `.agents/custom/` | Team and user overrides, including the installation preset. |
| `.agents/hx/` | Local run state, event logs and the install record. |
| `.gitignore` | A managed block for machine-local files and personal settings. |

## Where each agent reads instructions

| Agent | Entry points | Checks |
| --- | --- | --- |
| Claude Code | `CLAUDE.md` links to `AGENTS.md` when it does not already exist. `.claude/skills/` links to the shared skill pack. | `hx init --agents claude` merges `PreToolUse` and `Stop` into `.claude/settings.json`. The CLI handles step gates. |
| Codex | Reads `AGENTS.md` and `.agents/skills/` directly. | Uses `hx done` for step gates. The Codex adapter records setup without installing Claude Code hooks. |
| Other CLI-capable agents | Read the project instructions. Point the agent to `.agents/skills/` or use `hx init --skills-root .tools/skills` to expose the pack at another project-relative path. | Use the same CLI gates. |

The Claude Code `PreToolUse` hook checks supported file-write tools against the active step's allowed paths. The `Stop` hook can keep Claude Code on an unfinished step and skips runs waiting on a question. Shell commands are outside the file-write hook's scope. The harness is a workflow control, and the environment remains responsible for sandboxing and permissions.

Confirm setup with `hx doctor`, then open [First workflow](First-workflow).
