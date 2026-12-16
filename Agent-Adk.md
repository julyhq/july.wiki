# July ADK

**Send a task from your app. Get a streamed answer. Let the agent call your functions when it needs to act.**

July handles the conversation with the model and the loop of choosing a tool, reading its result,
and deciding what to do next. Your app supplies the task, controls access to its tools, and displays the result.

## Start with one response

Choose the language your app already uses:

- **[JavaScript quickstart](Agent-Adk-Ts)** - Node.js 20+, also usable from TypeScript.
- **[Python quickstart](Agent-Adk-Python)** - Python 3.11+, no Node.js required.

Both guides end with a complete script that prints an answer. You do not need to understand the
wire protocol or manage subprocess pipes.

> **Warning**
>
> Preview: the packages are not published to npm or PyPI. You install them from a checkout of the repository, with a runtime you build from the same checkout. The quickstarts show how.

## Three pieces, one app

```text
Your app + ADK  <->  July runtime  <->  Model provider
      |
      +-- Your functions: read a sensor, query a database, call an API
```

| Piece | Its job |
| --- | --- |
| **ADK** | The JavaScript or Python library you import. It starts July, streams events and calls your tool handlers. |
| **Runtime** | The separate `july` executable. It manages conversations and the agent loop. |
| **Model provider** | The service July sends model requests to. Configure a provider or sign in with `july login`. |

The runtime runs locally, but that does **not** mean inference runs locally. Your configured
provider receives the prompt and the tool results you return to the model.

## The three objects you use

1. **Runtime** - the July process your app owns. Start it once; close it when your app is done.
2. **Session** - one conversation, with its own history, model and tools.
3. **Turn** - one prompt and the work it triggers. Stream its events, then read its final status.

A runtime can hold multiple sessions, but runs one active turn at a time. Reuse a session for
follow-up questions; create a new one for a separate conversation.

## After your first response

| Next goal | Guide |
| --- | --- |
| Let the agent call a function in your app | [Host tools](Agent-Adk-Tools) |
| Stop work, close the process, or handle an error | [Process & failures](Agent-Adk-Runtime) |
| Build your own client or inspect the JSON messages | [Protocol records](Agent-Protocol) |
| Use July from a terminal instead of code | [Agent quickstart](Agent-Quickstart) |

## What your build supports

The ADK uses `july cli agent rpc`. Check that your runtime has it:

```bash
july cli agent rpc --help
```

If the command is missing, rebuild the runtime from a current checkout. The ADK checks protocol compatibility when it starts the runtime. For negotiated capabilities and image limits, read `runtime.capabilities` and `runtime.limits` after ADK startup rather than assuming every build has the same features.
