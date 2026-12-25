# Import from Jan

If you used [Jan](https://github.com/janhq/jan) on this computer, the July desktop app can bring your conversations, settings, API keys and local models over. You choose which parts. Nothing is imported until you start it.

## Start an import

There are two places:

- **First-run setup.** If July finds Jan data, the welcome screen says how many conversations and local models Jan has. Click **Import from Jan**.
- **Settings > General.** Under **Import from Jan**, click **Import…**. The button is unavailable if July can't find Jan's data.

To find Jan, July reads the data folder location from Jan's `settings.json`, and otherwise looks in Jan's default data folder. This check only reads files. It does not open your system keychain.

Choose the parts you want, then click **Import**. **Stop import** ends it early: what was already imported stays. When it finishes, July reloads and shows a summary.

## What you can import

### Conversations

Copies Jan's conversations and assistants. July keeps any conversation or assistant it already has and does not merge them. July already has its own default assistant, so changes you made to Jan's default assistant are not copied.

### Settings and providers

**This replaces July's settings with Jan's**, apart from the update-check setting, which stays as you have it in July.

Some things are not imported:

- extension settings, including llama.cpp backend settings
- Jan's first-run state, model prompts and caches, and paused downloads
- Cowork sessions
- providers hosted on `jan.ai` or `menlo.ai`

Jan's MCP servers that July doesn't have are added **switched off**. Turn on the ones you want under **Settings > MCP Servers**. A server with the same name as one in July is skipped, and Jan's default Exa entry is left out.

### API keys

Copies your stored provider keys and Hugging Face token. A provider that already has a key in July keeps it. Sign-ins to Jan accounts are not imported. Your operating system may ask you to allow July to read each key. Jan's keys stay where they are. July keeps its own keys under its own name in the system keychain (`july-providers`), separate from Jan's.

### Local models

Brings over the llama.cpp and MLX models July doesn't already have. A model file that lives outside Jan's data folder, such as one you imported into Jan from your own folder, is not moved or copied: July points at the same file.

Pick how to bring the models over:

| Choice | Good | Bad |
| --- | --- | --- |
| **Share the files with Jan (hard links)** | Uses no extra disk space and doesn't change Jan. Deleting a model in one app keeps it in the other. | Needs Jan's and July's data folders on the same disk. |
| **Copy the files** | Works across disks, and each app has its own files. | Uses the disk space twice. Needs enough free space. |
| **Move them to a shared folder** | Uses no extra space, works across disks, and you choose where the models live. | Changes Jan. If the folder is moved or deleted, both apps lose the models. |

Hard links are preselected when both folders are on the same disk.

#### Shared folder

- Quit Jan before you start. A running Jan may undo the changes to its model settings.
- Choose a folder that is not inside Jan's or July's data folder, and does not contain either. Each model goes into `<folder>/<engine>/<model id>/`.
- Jan's `model.yml` for each model is rewritten to point at the new place. The original is kept beside it as `model.yml.before-july-import`.
- Deleting one of these models in either app leaves the model files in the shared folder for the other.

## Running it again

You can import again later. Conversations, assistants, models, API keys and MCP servers that July already has are skipped. Settings are replaced again with Jan's, so leave **Settings and providers** unchecked if you have changed settings in July since.
