# Overview

> **Note**
>
> July is an early project. It is a fork of Jan, started from Jan's last commit, and so far has [pre-releases](https://github.com/julyhq/july/releases) for macOS (Apple Silicon), Windows and Linux. The macOS and Windows builds are not signed yet. You can also [build it from source](Desktop-Install-Mac#build-from-source).

July is a local-first desktop app for running large language models on your own computer, with optional connections to cloud providers. Your conversations, assistants, settings and downloaded models stay on your computer. [Privacy](Desktop-Privacy) lists every network connection July can make and what triggers it.

## Get started

- [Quickstart](Desktop-Quickstart): first run and your first chat
- Install: [macOS](Desktop-Install-Mac), [Windows](Desktop-Install-Windows), [Linux](Desktop-Install-Linux)
- [Cowork (Preview)](Desktop-Cowork): hand July a task and it works through it on its own
- [Agents and the `july` CLI](Agent): run the same agent from a terminal
- [Integrations](Desktop-Integrations-Claude-Code): Claude Code, OpenClaw and MCP servers

## What it does

- **Local models:** download and run open models from Hugging Face with a bundled [llama.cpp](https://github.com/ggml-org/llama.cpp) engine (and MLX on Apple Silicon)
- **Cloud providers, if you want them:** OpenAI, Anthropic, Mistral, Groq and others, with your own API keys
- **Assistants and Projects:** reusable instructions, and shared instructions and files per project
- **Web search and file upload:** built-in tools, plus any [MCP](Desktop-Mcp) server you add
- **Local API server:** an OpenAI-compatible server on `localhost:1337` for other tools ([Local API server](Desktop-Api-Server))

## Principles

- **Open source:** [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) licensed, built in public.
- **No vendor lock-in:** switch freely between local and cloud models.
- **Nothing leaves your computer unless you start it or have opted in.**

## Community

- Bugs and feature requests: [GitHub Issues](https://github.com/julyhq/july/issues)
- Security problems: report them privately through [GitHub's private vulnerability reporting](https://github.com/julyhq/july/security/advisories/new)
- Contributing: [CONTRIBUTING.md](https://github.com/julyhq/july/blob/master/CONTRIBUTING.md)

## Acknowledgements

July builds on the work of others.

- [Jan](https://github.com/janhq/jan) and [Menlo Research](https://menlo.ai), whose code July started from ([License and attribution](License-and-Attribution))
- [llama.cpp](https://github.com/ggml-org/llama.cpp) and [GGML](https://github.com/ggml-org/ggml) for efficient inference
- [Tauri](https://tauri.app/), the framework the desktop app is built on
- [Model Context Protocol](https://modelcontextprotocol.io) for MCP integrations
- The open-source community for contributions, bug reports and improvements
