# Privacy

**July's rule: nothing leaves your computer unless you start it or have opted in.** July has no analytics of its own and doesn't add any.

This page is a copy of [PRIVACY.md](https://github.com/julyhq/july/blob/master/PRIVACY.md) in the repository, which is the authoritative version and is updated in the same pull request as any change that adds a network destination. If you find a connection that isn't listed there, please [open an issue](https://github.com/julyhq/july/issues); if it sends personal data, report it privately as described in [SECURITY.md](https://github.com/julyhq/july/blob/master/SECURITY.md).

July inherited Jan's code. The connections Jan made on its own (analytics, its download mirror, IDs sent with update checks, model and favicon fetches at launch) have been removed; [CHANGES.md](https://github.com/julyhq/july/blob/master/CHANGES.md) lists them.

## What stays on your computer

- Your conversations, assistants, settings, downloaded models and documents you attach.
- Models you run locally. Local inference with the bundled llama.cpp engine makes no network requests.
- API keys you enter for cloud providers, stored on your computer.

## Connections you start

These happen only when you do something that needs them.

| Destination | When | What is sent |
|---|---|---|
| Hugging Face (`huggingface.co` and its file CDN) | You search for or download a model, or start first-run setup, which fetches a small embedding model for document search | Search terms, model and file names; your Hugging Face token if you set one |
| Cloud model providers you configure (OpenAI, Anthropic, Mistral, Groq, DeepSeek, Azure OpenAI, others) | You chat with one of their models, or sign in to one | Your messages, attachments and tool results for that conversation, and your API key for that provider. Requests to OpenRouter also name July as the app (`X-Title`, `HTTP-Referer`), which identifies the app, not you |
| Web search provider you choose (Exa by default, or Tavily, SearXNG or You.com) | A model uses the web search tool in a conversation | The search query, and your key for that provider |
| Web pages | A model fetches a page with the web fetch tool, or you open a link | A normal web request for that page. Pages July fetches directly also see that July is asking (`july-websearch` and its version) |
| MCP servers you add | A model calls one of their tools | Whatever the tool call contains. Servers started with `npx` or `uvx` are downloaded from npm or PyPI the first time |
| `github.com` (this repository's releases) | You click **Check for Updates**, or you turn on **Automatic Update Check** (off by default), which then checks at launch and every hour | A request for the release metadata file, with July's version and platform in the user agent. No install or session ID |
| `raw.githubusercontent.com` (Jan's `janhq/model-catalog` repository) | You open the Hub, or start first-run setup, which suggests a model to download | A request for the catalog file. Nothing about you |
| `api.github.com` and `raw.githubusercontent.com` (the `anthropics/skills` repository) | You browse or import skills from the skill hub | Requests for the list of skills and the files of the skill you import. Nothing about you |

The local API server (`localhost:1337`) listens on your own computer only unless you change that setting.

## Optional telemetry you set up yourself

The `july` agent can export OpenTelemetry metrics, events and (if you opt in) traces to a collector you name. It does nothing until you configure it: see [Agent telemetry](Agent-Telemetry).

## The `july` agent and hosted providers

The `july` command-line agent calls only the model provider you configure or sign in to. `july login` asks which one; none is preselected.

One of the choices is Tokamak (`api.tokamak.sh`, `tokamak.sh`), a cloud model service run by Menlo Research. It is used only if you choose it in `july login` or `/login`, run `july auth status`, `july usage` or `/usage` while signed in to it, or chat with one of its models. Signing in requests a sign-in code and receives an API key, saved in `~/.jan/config.toml`. That key goes with later requests, and chatting sends your messages and tool results. The desktop app has no Tokamak sign-in.

A `july` binary you build from source has no update channel, so it makes no update requests. See [Providers](Agent-Providers).
