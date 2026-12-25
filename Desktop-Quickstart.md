# Quickstart

This guide takes you from a fresh install to your first chat.

> **Note**
>
> July is in pre-release. Download a [pre-release](https://github.com/julyhq/july/releases) for your system (see [Install on macOS](Desktop-Install-Mac), [Windows](Desktop-Install-Windows) or [Linux](Desktop-Install-Linux)), or [build it from source](Desktop-Install-Mac#build-from-source).

## First run

1. Launch July. A setup screen says "July needs to set up on your system" and explains what it will do. Click **Let's start**.
2. July checks your system and shows each step as it goes:
   - **Your first model:** it finds a recommended model and shows its size. Click **Download** to get it, or **Browse other models in the Hub** to pick another one.
   - **Hardware:** it reads your CPU and GPU, and the driver version if there is one.
   - **Local engine:** it prepares the llama.cpp engine and tells you whether it will use your GPU or run on the CPU. If the GPU can't be used, it says why, for example a missing library or a driver that needs updating.
   - **File search:** it downloads a small embedding model used to search the documents you attach.
3. When the checks finish, continue into the app. If a check needs attention, **Show details** explains it, **Re-run checks** tries again, and **Continue** moves on anyway.

Setup connects to the internet to fetch the model list and the models. The full list of connections is in [Privacy](Desktop-Privacy).

> **Tip**
>
> Coming from Jan? The setup screen offers to [import your conversations, settings, keys and models](Desktop-Import-From-Jan).

## Start chatting

Type a message and press Enter. Try asking:

- "Explain quantum computing in simple terms"
- "Help me write a Python function to sort a list"
- "What are the pros and cons of electric vehicles?"

> **Tip**
>
> July has built-in web search and fetch tools, so a model can look up current information. The search provider is set under **Settings > Web Search**; see [Web Search](Desktop-Web-Search).

## Download more models

The **Hub** is where you browse and download local models.

1. Open the **Hub** from the left sidebar.
2. Browse or search for a model, then click **Download**.
3. Once it has downloaded, select it from the model selector in any chat.

See [Hub and models](Desktop-Manage-Models) and the [local engine guide](Desktop-Local-Engine-Llama-Cpp).

## Local or cloud

July runs models two ways, and you can mix both in the same app:

- **Local models** run on your computer: private, offline, no API key.
- **Cloud models** run on a provider's servers (OpenAI, Anthropic, Google and others). They need your own API key.

To connect a cloud provider:

1. Go to **Settings** > **Model Providers**.
2. Select a provider and paste your API key.
3. Choose one of its models in the model selector and start chatting.

Running your own server, or a provider July doesn't list? Connect any OpenAI- or Anthropic-compatible endpoint: see [Custom endpoints](Desktop-Remote-Models-Custom-Endpoint). Per-provider guides start at [OpenAI](Desktop-Remote-Models-Openai).

## Next steps

- [Projects](Desktop-Projects): shared instructions and files for a group of conversations
- [Assistants](Desktop-Assistants): reusable instructions
- [MCP](Desktop-Mcp): connect external tools
- [Agents and the `july` CLI](Agent): run the agent from a terminal
