# Command line

July includes a command-line program, `july`. It is the same code as the app, built without the desktop window. It is also the [July agent](Agent): bare `july` opens the agent's terminal interface.

July has no downloadable CLI yet. Build it from a checkout of the repository:

```bash
git clone https://github.com/julyhq/july
cd july/src-tauri/jan-cli
cargo build --release --no-default-features --features cli
```

The program is `src-tauri/target/release/july`. Rust is pinned in `rust-toolchain.toml`; see [Install on macOS](Desktop-Install-Mac#build-from-source) for the prerequisites.

## Commands

| Command | What it does |
|---|---|
| `july` | Opens the interactive agent interface. See [Agent quickstart](Agent-Quickstart). |
| `july cli threads` | Lists and inspects the conversation threads saved by the app. |
| `july cli models` | Lists the models exposed by the configured providers. |
| `july cli agent run` | Runs the agent on a task without the interface. See [Agent CLI](Agent-Cli). |
| `july cli mcp` | Lists and manages the MCP servers in `mcp_config.json`. |
| `july cli worktrees` | Lists (`list`) and prunes (`prune`) the checkouts that subagents left behind. |
| `july config` | Manages provider credentials in `~/.jan/config.toml`. |
| `july plugin` | Lists, installs, removes and searches project-local plugins. |
| `july mcp serve` | Serves the agent's built-in tools to another agent over MCP. |
| `july update` | Updates a downloaded build of the program. A build you compiled yourself is updated by building it again. |

Run `july --help`, or `july <command> --help`, for the options of each command. They come from the same source as the program, so they always match the version you built.

> **Note**
>
> Jan's documentation describes `jan serve` and `jan launch`. July's program has no `serve` or `launch` command.

## More

- [Agent](Agent): what the agent is and how it works
- [Agent CLI](Agent-Cli): running the agent from scripts
- [MCP servers](Desktop-Mcp): the servers the app and the CLI share
