# July Data Folder
July stores your data locally in JSON format. Your data is yours alone.

## Open July Data Folder

Via July:
1. Go to **Settings** > **General** > **App Data**. The current location is shown there, and you can change it.
2. To see the logs, use **App Logs** on the same page: **Open Logs** opens them, **Reveal Logs** shows the folder.

Via Terminal:

```bash
# Windows
cd %APPDATA%/July/data

# Mac
cd ~/Library/Application\ Support/July/data

# Linux (default — resolves via XDG_DATA_HOME)
cd ~/.local/share/July/data
```

> **Note**
>
> The data folder location can be changed under **Settings > General > App Data**. Once changed, the path above no longer applies; check the Settings page for the active location. July uses its own folders. It reads Jan's only to detect Jan and to run an [import from Jan](Desktop-Import-From-Jan) that you start.


## Directory Structure

Inside the data folder you will typically find:

```sh
settings.json
mcp_config.json
provider_secrets.enc
/agent-workspace/
  /memory/
  /skills/
  /subagents/
  /sessions/<session_id>/
  /threads/<thread_id>/
/cowork-exports/
/dropped-files/
/assistants/
  /jan/
    assistant.json
/extensions/
  extensions.json
  sources.json
  /<extension_id>/<version>/
  /.staging/
/logs/
  app.log
/llamacpp/
  router.preset.ini
  /models/
    <org>/<repo>/
      model.yml
      model.gguf
/mlx/
  /models/
    <model_id>/
      model.yml
/threads/
  /<thread_id>/
    messages.jsonl
    thread.json
/openclaw/
/.npx/
/.uvx/
```

### Settings files

- `settings.json`: July's settings, written by the app's backend settings store.
- `mcp_config.json`: your [MCP server](Desktop-Mcp) configuration.
- `provider_secrets.enc`: your provider API keys, encrypted. July keeps them in the operating system's keyring when it can, and uses this file as the fallback.

### `.npx/` and `.uvx/`
Caches used for MCP servers started with `npx` or `uvx`.

### `agent-workspace/`
The agent workspace, shared by the [Cowork](Desktop-Cowork) surface
(only in dev and nightly-versioned builds) and the [July agent](Agent). Memories (`memory/`),
skills (`skills/`), and saved subagent definitions (`subagents/`) live here
permanently. Each Cowork task and each chat thread that uses agent tools gets
a sandbox under `threads/<thread_id>/` - the agent can only write inside its
own sandbox. `sessions/<session_id>/` holds the sandboxes of Cowork sessions
from earlier nightly builds; they are kept as a backup after being copied into
`threads/` (see [Sessions from Earlier Versions](Desktop-Cowork#sessions-from-earlier-versions)).

### `cowork-exports/`
Created when you **Export** a Cowork task that could not be imported. Each file
is the task's full conversation as JSON.

### `assistants/`
Where AI personalities live. The default one (`/assistants/jan/`):

```json
{
  "avatar": "👋",
  "id": "jan",
  "name": "July",
  "created_at": 1747029866.542,
  "description": "July is a helpful desktop assistant that can reason through complex tasks and use tools to complete them on the user's behalf.",
  "instructions": "…",
  "parameters": {}
}
```

The assistant's `id` is still `jan`. Its instructions, and any you write, are shown under **Settings > Assistants**.

### `extensions/`
Third-party [extensions](Desktop-Extensions) you installed. Built-in
extensions are part of the app and are not stored here.

- `extensions.json`: what is installed, from where, the active and previous
  version, the permissions you granted, and whether safe mode is on. Manage it
  from **Settings > Extensions** rather than by hand; an unreadable file is moved
  aside to `extensions.json.corrupt-<timestamp>` and July starts with an empty list.
  The `@janhq/` folders that Jan's builds from before runtime extensions kept here
  for their built-in extensions are removed on the first launch.
- `sources.json`: the index sources you added, with their pinned public keys.
- `<extension_id>/<version>/`: the unpacked package of the active version and,
  after an update, the previous one kept for rollback.
- `.staging/`: packages being checked or waiting for your consent.

Settings of extensions are stored with July's other settings (secret ones in the
OS keyring). A factory reset removes this folder.

### `logs/`
Application logs (`logs/app.log`).

### `llamacpp/models/` and `mlx/models/`
Installed models, organised per engine. Each model has its own `model.yml`:

```yaml
model_path: llamacpp/models/<org>/<repo>/<file>.gguf
name: <repo>
size_bytes: 2999182272
embedding: false
model_sha256: <sha256 of the file>
```

> **Note**
>
> Full parameters: [here](Desktop-Model-Parameters)


### `threads/`
Chat archive. Each thread has its own folder (`threads/<thread_id>/`, where the ID is a [ULID](https://github.com/ulid/spec)) containing:

- `messages.jsonl`: the messages of the thread, one JSON object per line.
- `thread.json`: the thread's details:

| Field | Description |
|---|---|
| `id` | Thread identifier |
| `title` | Thread name |
| `assistants` | The assistant the thread uses |
| `model` | The model the thread uses: its `id` and `provider` |
| `updated` | Time of the last update |
| `isFavorite` | Whether the thread is a favorite |
| `metadata` | Additional data, for example the project the thread belongs to |

## Delete July data

Uninstall steps for each platform, including the command that deletes the data, are on the install pages: [macOS](Desktop-Install-Mac#uninstall), [Windows](Desktop-Install-Windows#uninstall) and [Linux](Desktop-Install-Linux#uninstall). To reset the app's settings without uninstalling, use **Settings > General > Reset to Factory Settings**.
