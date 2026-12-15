# JavaScript Quickstart

**Run a script that asks July a question and prints its answer as it arrives.**

You need **Node.js 20+** and access to a model provider. You also need a checkout of the July repository and the Rust toolchain, to build the runtime. There is no TypeScript build step.

> **Warning**
>
> The ADK is a preview. It is not published to a package index, so you install it from a checkout of the repository, together with a runtime you build yourself.



### Install the ADK and runtime

The ADK is not published to npm. Install it from a checkout of the repository (`/path/to/july` below):

```bash
mkdir july-js-demo && cd july-js-demo
npm init -y
npm install /path/to/july/packages/adk
```

On Windows, give the path to `packages\adk` in the same way, for example `npm install C:\path\to\july\packages\adk`.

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

Save this complete example as `hello.mjs` in `july-js-demo`:

```js filename="hello.mjs"
import { JanRuntime } from '@janhq/adk'

const runtime = await JanRuntime.start()
try {
  const session = await runtime.createSession({ ephemeral: true, builtins: false })
  const turn = await session.prompt('Explain what a mutex is in one sentence.')

  for await (const event of turn) {
    if (event.type === 'token') process.stdout.write(event.text)
  }

  const result = await turn.result()
  if (result.stopReason === 'error') throw new Error(result.error)
  console.log(`\nFinished: ${result.stopReason}`)
} finally {
  await runtime.close()
}
```

```bash
node hello.mjs
```

The answer depends on your model. A successful run prints answer text followed by
`Finished: completed`.


## What just happened?

- `start()` launched the July runtime and checked its protocol version.
- `createSession()` created a conversation. `ephemeral: true` avoids saving it; `builtins: false`
  disables built-in and external tool sources, so this first example only answers a question.
- `prompt()` started a turn. Each `token` event contains another piece of the answer.
- `result()` returned the final status. `close()` ended the process, even if the script failed.

Send another prompt on the same `session` to continue the conversation. To select a specific
configured model, add `model: 'provider/model-id'` to `createSession()`.

TypeScript uses the same API; the installed package includes type declarations.

## If it fails

| Problem | What to do |
| --- | --- |
| Cannot find `@janhq/adk` | Run the `npm install` command above in `july-js-demo`, and keep `hello.mjs` there. |
| Cannot start `jan` | Add it to PATH, or pass its absolute path as `JanRuntime.start({ bin: '/path/to/jan' })`. |
| Unknown `rpc` command or protocol mismatch | Rebuild the runtime from a current checkout (see above), then retry startup. |
| No model, authentication error, or provider error | Run `jan login` or fix the provider configuration. A model override must name a model that provider serves. |

See [Process & failures](Agent-Adk-Runtime) for error handling in an application.

## Next: give the agent a function

The first script cannot act on your app. Add a [host tool](Agent-Adk-Tools) when you want it
to read application data or perform an action.
