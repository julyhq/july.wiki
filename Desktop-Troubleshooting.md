# Troubleshooting

## Get the logs

Logs are the first thing to look at, and the first thing to attach when you [open an issue](https://github.com/julyhq/july/issues).

**In the app:** **Settings** > **General** > **App Logs**. **Open Logs** opens the log, and **Reveal Logs** shows its folder.

**In a terminal:** July writes app, server and engine messages to `logs/app.log` in the [data folder](Desktop-Data-Folder). July keeps the current log and up to five rotated ones.

```bash
# macOS
tail -n 50 ~/Library/Application\ Support/July/data/logs/app.log
# Linux
tail -n 50 ~/.local/share/July/data/logs/app.log
```

On Windows the file is `%APPDATA%\July\data\logs\app.log`.

Local model output from llama.cpp appears in the same file, prefixed with `[llamacpp-router]`. These lines are the best source when a model fails to load or crashes.

> **Warning**
>
> Logs can contain file paths and parts of your prompts. Read them and remove anything private before you share them.

## A model fails to load

1. Open **Settings** > **Model Providers** > **llama.cpp** and note the engine **version**, **build** and **commit**. Include them in your report.
2. If the model failed, July offers **Check why this model failed**. It runs the operations the model needs and reports which one failed.
3. Try a smaller model or a smaller context size. The most common cause is not enough memory.
4. Check the log (above) for lines that start with `[llamacpp-router]`.

## July won't start, or crashes on launch

1. **Another July is already running.** July allows one instance, so starting it again only focuses the existing window. If you can't see a window, look for July in the system tray or in your task manager, and quit it.
2. **Damaged settings.** Quit July, then move `settings.json` out of the way. It is in the `July` folder that holds the data folder (for example `~/Library/Application Support/July/settings.json`). July writes a new one on the next launch, and your models and chats stay where they are. To reset everything instead, see [Settings](Desktop-Settings#reset-to-factory-settings).
3. **The port is taken.** If the [Local API Server](Desktop-Api-Server) can't start, another program may be using the port (1337 by default). Change the port in **Settings** > **Local API Server**.

If July still won't start, uninstall it and delete its data, as described on the install page for your system: [macOS](Desktop-Install-Mac#uninstall), [Windows](Desktop-Install-Windows#uninstall), [Linux](Desktop-Install-Linux#uninstall).

## The data folder can't be changed in the app

If the app can't relocate the data folder (**Settings** > **General** > **App Data**), you can change it by hand:

1. Quit July completely (use **Quit** in the tray menu if it's in the tray).
2. Open `settings.json` in the `July` folder (`%APPDATA%\July\` on Windows, `~/Library/Application Support/July/` on macOS, `~/.local/share/July/` on Linux).
3. Set the `data_folder` value to the folder you want. On Windows, write each backslash twice: `"D:\\July\\data"`.
4. Copy your data from the old folder to the new one if you want to keep it, then start July.

You can also set the `JAN_DATA_FOLDER` environment variable. It overrides the setting.

## July doesn't use my GPU

July picks the GPU backends when you build it (see [Install on Linux](Desktop-Install-Linux#choosing-gpu-backends), `JAN_ENGINE_VARIANT`). The default is Vulkan.

1. Open **Settings** > **Hardware** and check that your GPU is listed under **GPUs** and switched on.
2. If the GPU is available through more than one API, choose the one you want under its name.
3. If you plugged in or woke a GPU while July was running, press **Refresh**.
4. Make sure your system's graphics driver is up to date. On Linux, `vulkaninfo` (from the Vulkan tools) shows whether Vulkan sees your GPU.
5. Look in the log for lines about GPU detection, and include them in your report.

## Cloud providers: "Failed to fetch" and similar errors

- Check the **Base URL** and the API key under **Settings** > **Model Providers**, and use **Test keys**.
- If you are behind a proxy, see [HTTPS Proxy](Desktop-Settings#https-proxy).
- A cloud provider can only be reached with the network on. Local models don't need it.

## Still stuck

Search the [issues](https://github.com/julyhq/july/issues) and open a new one with the version of July, your system, what you did, and the relevant log lines.
