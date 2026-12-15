# Overview

July agent is an AI agent that lives in your terminal. You give it a task in plain language, and it
reads files, edits them, runs commands, and searches the web until the work is done - asking for
your approval before anything touches your machine.

It uses the providers you have already configured in July, so if you're a July user there is
nothing new to sign up for.

```bash
jan
```

That single command opens the interactive console in whatever directory you're in.

## July agent and July

They're two front ends onto the same stack, built for different jobs. July is where you run
models on your own hardware and work in a GUI. July agent is where you point a model at a folder and
let it work.

| | July | July agent |
| --- | --- | --- |
| Interface | Desktop app | Terminal, interactive or headless |
| Where models run | Locally via llama.cpp or MLX, or a cloud provider | Cloud providers, or any OpenAI-compatible endpoint |
| Works on | Conversations, projects, and files you attach | A project folder on disk |
| Files and shell | Through MCP servers you add | Built in - read, write, edit, and run commands, each gated by approval |
| MCP servers | Yes | Yes, the same ones |
| Skills and memory | Yes | Yes, the same ones |

Neither replaces the other. A common setup is July serving a local model, with July agent
pointed at it - see [running against local models](Agent-Providers#your-own-hardware).

Provider settings, MCP servers, [skills, and memory](Agent-Skills)
are all shared, so anything you set up in one is already there in the other.

## Install

> **Warning**
>
> July agent is a preview. July has no downloadable build of it yet, so you build it from a checkout of the repository. You need Rust (see `rust-toolchain.toml`).

**macOS / Linux**

```bash
git clone https://github.com/julyhq/july
cd july
scripts/install-jan-agent.sh --source
```

It installs to `~/.local/bin` by default. Choose another directory with `--dir DIR` or `JAN_INSTALL_DIR`, and make sure the directory is on your `PATH`.

**Windows**

```powershell
git clone https://github.com/julyhq/july
cd july
.\scripts\install-jan-agent.ps1 -Source -AddToPath
```

It installs to `%USERPROFILE%\.local\bin`. `-AddToPath` adds that directory to your user `PATH`; open a new terminal afterwards.

> **Warning**
>
> Always use `--source` (`-Source` on Windows). Without it, the script downloads a build from Jan's servers, which July does not operate.

Source builds don't self-update: `jan update` does nothing for them. To update, pull the repository and run the script again.

Then check it landed:

```bash
jan --version
```

The [Quickstart](Agent-Quickstart) covers connecting a provider and finishing a first task.
Looking for the desktop app instead? See [Install on macOS](Desktop-Install-Mac), [Windows](Desktop-Install-Windows) or [Linux](Desktop-Install-Linux).

## What it can do

- **Read and change a project** - open files, make targeted edits, create new ones.
- **Run commands** - build, test, grep, and read the output to decide what to do next.
- **Search the web** - look things up mid-task when the answer isn't in your project.
- **Use your MCP servers** - every connector configured in July is available here too.
- **Follow your project's skills** - reusable procedures it loads when a task calls for them.
- **Remember across sessions** - durable facts about the project, kept as files you can review.
- **Delegate** - split large jobs across [subagents](Agent-Subagents) that work in parallel.
- **Keep working toward a goal** - `/goal` keeps it going until a condition you set is true.

> **Note**
>
> July agent ships no inference engine of its own, so a model always runs somewhere else. That can be a
> cloud provider, or your own machine - point it at any OpenAI-compatible endpoint, such as July
> Desktop's [local API server](Desktop-Api-Server), with `jan config set --base-url`.


## Get started

  - [Quickstart](Agent-Quickstart): Install July agent, connect a provider, and finish your first task.
  - [Interactive console](Agent-Console): Slash commands, keyboard shortcuts, and how a session works.
  - [Tools & permissions](Agent-Permissions): What the agent can do, and how approval keeps you in control.
  - [Configuration](Agent-Project-Config): Providers, `agent.toml`, and per-project instructions.
  - [Subagents](Agent-Subagents): Delegate parts of a task to agents that run in parallel.
  - [CLI reference](Agent-Cli): Every flag and subcommand, including headless runs for scripts and CI.

## Staying in control

The agent edits files and runs commands without stopping to ask. File paths are checked against the
project root, and anything in `[tools] deny` is refused outright - but
shell commands are not sandboxed by default, so one runs with your own access.

Three ways to change that:

- **Plan mode** (`jan --plan`) makes the session read-only. The agent investigates and proposes, but
  cannot change anything.
- **Safe mode** (`jan --safe`) asks before every write and shell command, instead of auto-approving
  them.
- **Sandbox** (`jan --sandbox`) confines shell commands to the project with an OS sandbox. Off by
  default on the CLI, always on in the desktop app.

See [Tools & permissions](Agent-Permissions) for the full picture.
