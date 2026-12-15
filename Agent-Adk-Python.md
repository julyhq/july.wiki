# Python Quickstart

**Run a script that asks July a question and prints its answer as it arrives.**

You need **Python 3.11+** and access to a model provider. You also need a checkout of the July repository and the Rust toolchain, to build the runtime. Python talks directly to the July runtime.

> **Warning**
>
> The ADK is a preview. It is not published to a package index, so you install it from a checkout of the repository, together with a runtime you build yourself.



### Install the ADK and runtime

The ADK is not published to PyPI. Install it from a checkout of the repository (`/path/to/july` below), into an isolated environment:

**macOS / Linux**

```bash
mkdir july-python-demo && cd july-python-demo
python3 -m venv .venv
source .venv/bin/activate
python -m pip install /path/to/july/adk/python
```

**Windows PowerShell**

```powershell
mkdir july-python-demo; cd july-python-demo
py -3 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install C:\path\to\july\adk\python
```

Build and install the `jan` runtime from a checkout of the repository. This needs Rust (see `rust-toolchain.toml`); the [build prerequisites](Desktop-Install-Mac#build-from-source) are the same as for the app.

**macOS / Linux**

```bash
git clone https://github.com/julyhq/july
cd july
scripts/install-jan-agent.sh --source
export PATH="$HOME/.local/bin:$PATH"
```

**Windows PowerShell**

```powershell
git clone https://github.com/julyhq/july
cd july
.\scripts\install-jan-agent.ps1 -Source -AddToPath
```

Open a new terminal afterwards so the new `PATH` applies. Always pass `--source` (`-Source` on Windows): without it the script downloads a build from Jan's servers, which July does not operate.

```bash
jan cli agent rpc --help
```

If you already have a runtime built from a current checkout, skip its installation.

### Connect a model

Sign in to Tokamak:

```bash
jan login
```

Or [configure your own provider](Agent-Quickstart#connect-a-provider). Both the CLI and ADK
use July's provider configuration. If you have already configured July, skip this step.

### Save and run the script

Save this complete example as `hello.py` in `july-python-demo`:

```python filename="hello.py"
from jan_adk import JanRuntime

with JanRuntime.start() as runtime:
    session = runtime.create_session(ephemeral=True, builtins=False)
    turn = session.prompt("Explain what a mutex is in one sentence.")

    for event in turn:
        if event["type"] == "token":
            print(event["text"], end="", flush=True)

    result = turn.result()
    if result.stop_reason == "error":
        raise RuntimeError(result.error)
    print(f"\nFinished: {result.stop_reason}")
```

```bash
python hello.py
```

The answer depends on your model. A successful run prints answer text followed by
`Finished: completed`.


## What just happened?

- `start()` launched the July runtime and checked its protocol version.
- `create_session()` created a conversation. `ephemeral=True` avoids saving it; `builtins=False`
  disables built-in and external tool sources, so this first example only answers a question.
- `prompt()` started a turn. Each `token` event contains another piece of the answer.
- `result()` returned the final status. Leaving the `with` block closed the runtime, including
  when an exception occurred.

Send another prompt on the same `session` to continue the conversation. To select a specific
configured model, add `model="provider/model-id"` to `create_session()`.

The Python API is synchronous: iterating a turn waits for events. In an async application, run
blocking ADK work in a worker thread rather than on your event loop.

## If it fails

| Problem | What to do |
| --- | --- |
| `ModuleNotFoundError: jan_adk` | Activate the demo's virtual environment and run the `pip install` command above with that Python. |
| Cannot start `jan` | Add it to PATH, or pass its absolute path as `JanRuntime.start(bin="/path/to/jan")`. |
| Unknown `rpc` command or protocol mismatch | Rebuild the runtime from a current checkout (see above), then retry startup. |
| No model, authentication error, or provider error | Run `jan login` or fix the provider configuration. A model override must name a model that provider serves. |

See [Process & failures](Agent-Adk-Runtime) for error handling in an application.

## Next: give the agent a function

The first script cannot act on your app. Add a [host tool](Agent-Adk-Tools) when you want it
to read application data or perform an action.
