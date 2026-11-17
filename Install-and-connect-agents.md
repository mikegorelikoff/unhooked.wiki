# Install and connect agents

## Install the CLI

The public preview installer requires no GitHub login. It currently ships Apple Silicon and Intel packages. Linux and Windows users with an existing source checkout can use `cargo install --locked --path crates/unhooked-cli` with Rust 1.96 or newer. Public packages for Linux and Windows are pending.

```sh
curl -fsSL https://github.com/mikegorelikoff/unhooked/releases/download/v0.1.0-preview.1/install.sh -o install-unhooked.sh &&
  sh install-unhooked.sh &&
  export PATH="$HOME/.local/bin:$PATH" &&
  hx --version
```

The preview binary prints `hx 0.1.0`. Set `HX_INSTALL_DIR` to choose an installation directory. Put that directory on the `PATH` of the process that launches your agent, so its hooks can find `hx`. Persist the path in your shell configuration to make it available in new terminals.

The binaries declare macOS 11.0 for Apple Silicon and macOS 10.12 for Intel as deployment targets. Preview tests ran on macOS 26.3.1, with the Intel build running under Rosetta.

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

If you already have a `CLAUDE.md`, run `hx init --agents claude --claude-md import` to add a managed `@AGENTS.md` import while keeping your existing instructions.

The Claude Code `PreToolUse` hook checks supported file-write tools against the active step's `## Allowed` block when it declares one and protects `.agents/hx/` during an unfinished run. The `Stop` hook can keep Claude Code on an unfinished step and skips runs waiting on a question. Shell commands are outside the file-write hook's scope. An internal hook error is reported and lets the agent continue. The harness is a workflow control, and the environment remains responsible for sandboxing and permissions.

An alternate skills directory contains per-skill links or generated copies. The canonical pack and standard `hx start` paths stay under `.agents/skills/`. Use `hx sync` to refresh generated copies.

Confirm setup with `hx doctor`, then open [First workflow](First-workflow).
