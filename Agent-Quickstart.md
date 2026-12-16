# QuickStart

Get July agent running and finish a real task in a few minutes. You need a terminal and an API key
for one model provider.


### Install

> **Warning**
>
> July agent is a preview. July has no downloadable build of it yet, so you build it from a checkout of the repository. You need Rust (see `rust-toolchain.toml`).

**macOS / Linux**

```bash
git clone https://github.com/julyhq/july
cd july
scripts/install-july-agent.sh
```

It installs to `~/.local/bin` by default. Choose another directory with `--dir DIR` or `JAN_INSTALL_DIR`, and make sure the directory is on your `PATH`.

**Windows**

```powershell
git clone https://github.com/julyhq/july
cd july
.\scripts\install-july-agent.ps1 -AddToPath
```

It installs to `%USERPROFILE%\.local\bin`. `-AddToPath` adds that directory to your user `PATH`; open a new terminal afterwards.

Source builds don't self-update: `july update` does nothing for them. To update, pull the repository and run the script again.

Check it worked:

```bash
july --version
```


### Connect a provider

July agent has no local inference engine - it calls a remote provider. Point it at one:

```bash
july config set --provider anthropic --api-key sk-ant-...
```

Or let July ask which provider to sign in to:

```bash
july login
```

The choices are OpenAI (listed as Codex), Anthropic (listed as Claude), OpenCode, DeepSeek and Tokamak; none is preselected. See [Signing in](Agent-Providers#signing-in).

Confirm what's configured (keys are redacted):

```bash
july config list
```

> **Note**
>
> Already using July? July agent picks up the providers you configured there, so you can skip
> this step entirely.


### Open the console

Change into the project you want to work on, then:

```bash
july
```

You get an interactive console: type a message, press <kbd>Enter</kbd>. The agent works in the
directory you launched it from.

### Give it a task

Start with something small and verifiable:

```
Read the README and tell me how to run the tests
```

It will read files and answer. Nothing has changed on disk yet - reading is free.

Now ask for a change:

```
Add a --version flag to the CLI and update the README to document it
```

This time the agent asks before it writes:

```
write src/cli.rs
  y  yes, once
  a  yes, and don't ask again this session
  n  no
```

Press <kbd>y</kbd> to allow it once, <kbd>a</kbd> to stop being asked for that kind of call, or
<kbd>n</kbd> to refuse. You stay in the loop for every write and every shell command.

### Watch it work

While the agent runs you'll see each tool call as it happens, and a receipt when the turn ends:

```
  Worked for 12s • 14:02 • ↑ 43K ↓ 1.1K • 45.6/s
```

That's how long the turn took, when it finished, context sent, tokens produced, and throughput.

Press <kbd>Esc</kbd> at any point to cancel the current turn. Press <kbd>Ctrl</kbd>+<kbd>D</kbd> to
quit.


## Pick up where you left off

Sessions are saved per project. To continue the most recent one:

```bash
july -c
```

Or choose from a list inside the console with `/resume`.

## Try these next

Three things worth doing on your first day:

**Explore before changing.** Start read-only so the agent can investigate without touching anything:

```bash
july --plan
```

It will study the project and propose a plan. Type `/plan exit` when you're ready to let it act.

**Set a finish line.** Instead of babysitting turn by turn, tell it what "done" means:

```
/goal all tests in tests/auth pass
```

The agent keeps working and re-checking until that holds.

**Seed a task from the shell.** Handy in a script or an alias:

```bash
july --task "fix the failing test in tests/auth"
```

## Where to go next

  - [Interactive console](Agent-Console): Every slash command and keyboard shortcut.
  - [Tools & permissions](Agent-Permissions): What the agent can reach, and how to widen or narrow it.
  - [Configuration](Agent-Project-Config): Per-project instructions, models, and budgets.
  - [Subagents](Agent-Subagents): Split a big job across agents running in parallel.

## Troubleshooting

**`july: command not found`** - the install directory isn't on your `PATH`. The installer prints a
note when it detects this. Add `~/.local/bin` to your shell profile. On Windows, re-run the installer
with `-AddToPath` (see [Install](#install)) and open a new terminal. If the installer warns that
another `july` comes first on your `PATH`, remove the entry it names.

**"no providers configured"** - run `july config set --provider <id> --api-key <key>`, or `july login`
to pick a provider and sign in. `july config path` prints the file it reads.

**The agent won't edit anything** - you're in plan mode. Type `/plan exit`.

**Model errors or an unexpected model** - `/model` inside the console lists what's available and
switches on the spot. `july config list` shows which providers are wired up.
