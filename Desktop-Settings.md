# Settings

Open **Settings** with the settings icon in the bottom left corner of July. The menu has these pages:

**General**, **Appearance**, **Assistants**, **Attachments**, **Local API Server**, **HTTPS Proxy**, **Web Search**, **Hardware**, **MCP Servers**, **Model Providers**, **Shortcuts** and **Extensions**. Under **Integrations** there is a **Claude Code** page (see [Claude Code](Desktop-Integrations-Claude-Code)). Builds that include [Cowork](Desktop-Cowork) also show an **Agent** page.

## Model providers

**Settings** > **Model Providers** is where models and providers are managed.

- **llama.cpp** lists your local models. Use **Import** to link a GGUF file already on your computer (July links to it in place). **Start** and **Stop** load and unload a model. The gear icon next to a model opens its own settings; see [Model parameters](Desktop-Model-Parameters) and [Local AI engine](Desktop-Local-Engine-Llama-Cpp). Deleting a model asks you to confirm; **Delete All** removes every downloaded model.
- **Add Provider** connects a cloud or custom endpoint. Each provider has a **Base URL** and **API keys**, with **Test keys** to check them and **Add key** for fallback keys. See [Cloud providers](Desktop-Remote-Models-Openai).
- To search for a model by its Hugging Face ID, enter it in the [Hub](Desktop-Manage-Models)'s search bar.

### Hugging Face token

Some Hugging Face models need a token, for example Meta's Llama models. Create one at [Hugging Face Tokens](https://huggingface.co/docs/hub/en/security-tokens) and enter it under **Settings** > **General** > **HuggingFace Token**. July sends it only to Hugging Face (see [Privacy](Desktop-Privacy)).

## General

- **App Data:** where July keeps your data. See [Data folder](Desktop-Data-Folder).
- **App Logs:** **Open Logs** opens the logs, **Reveal Logs** shows the folder.
- **Check for Updates** and **Automatic Update Check:** July checks this repository's GitHub releases only when you click the button, or if you turn the automatic check on (off by default). If July can't reach the update server, it says the check failed instead of saying you're up to date. See [Privacy](Desktop-Privacy).
- **HuggingFace Token:** see above.
- **Enter Adds a New Line:** pressing Enter in the chat box adds a new line instead of sending; use the send button to send. Off by default. Useful with an input method (IME), where Enter confirms a conversion.
- **Close button minimizes to the system tray:** keeps July running in the system tray when you close the window, instead of quitting. Click the tray icon to open it again or to quit. Some Linux desktops, including stock GNOME, don't show tray icons unless an AppIndicator extension is installed.
- **Import from Jan:** brings your data over from Jan. See [Import from Jan](Desktop-Import-From-Jan).
- **Reset to Factory Settings:** see below.

Closing the window also keeps July in the tray while the Local API Server is running and **Settings** > **Local API Server** > **Run in background** is on.

### Change the data folder

1. Next to **App Data**, choose to change the location and pick a new folder. It can't be a drive's root directory.
2. A dialog titled **Change Data Folder Location** shows the current and the new location, and warns that July will move all your data there and restart.
3. Click **Change Location**.

### Reset to Factory Settings

This resets July's settings to their defaults and can't be undone. Use it only if the app is corrupted. The confirmation dialog lets you choose what to keep:

- **Keep application data:** your chat history and conversations are preserved.
- **Keep all models and configurations:** downloaded models, engine settings and MCP configurations are preserved.
- **Clear cached interface data:** removes the cached local storage and UI preferences kept by the app window, so the interface returns to its default state.

Click **Reset** to confirm. July restarts.

## Appearance

**Settings** > **Appearance** (the page itself is titled Interface) controls the theme, font size, window background and primary colors, and the code block style. **Reset to Default** restores the interface settings. A **Spell Check** option enables spell check in your threads.

## Hardware

**Settings** > **Hardware** shows your CPU, RAM and GPUs. Under **GPUs** you can turn each GPU on or off and choose which API the engine uses for it, such as CUDA or Vulkan. See [Local AI engine](Desktop-Local-Engine-Llama-Cpp#choosing-which-gpu-llamacpp-uses).

## HTTPS Proxy

Route July's network traffic through a proxy.

> **Note**
>
> Model download speeds may be affected by the proxy. The proxy doesn't change which servers July talks to; see [Privacy](Desktop-Privacy).

1. Turn the proxy on and enter the **Proxy URL**, for example `http://proxy.example.com:8080`.
2. If the proxy needs credentials, fill in **Authentication** (username and password).
3. **No Proxy** takes a comma-separated list of hosts to bypass, for example `localhost,127.0.0.1,.local`.

**SSL Verification** has four toggles. **Ignore SSL Certificates** allows self-signed or unverified certificates, which some corporate proxies need but reduces security. Only turn it on if you trust your proxy. **Proxy SSL**, **Proxy Host SSL**, **Peer SSL** and **Host SSL** control whether the certificates of the proxy, the proxy's host, peers and destination hosts are validated.

## Other settings pages

- **Local API Server:** [Local API server](Desktop-Api-Server)
- **Web Search:** [Web search](Desktop-Web-Search)
- **MCP Servers:** [MCP](Desktop-Mcp)
- **Assistants:** [Assistants](Desktop-Assistants)
- **Extensions:** [Extensions](Desktop-Extensions)
- **Attachments:** [File upload](Desktop-File-Upload)
