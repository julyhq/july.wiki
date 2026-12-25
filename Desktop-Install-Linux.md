# Install on Linux

Download the `.deb` or the AppImage from the [releases page](https://github.com/julyhq/july/releases), or build July from source.

## Requirements

- Most distributions work. The release builds are made on Ubuntu as a `.deb` and an AppImage.
- GPU acceleration is available through Vulkan (the default engine build), and through CUDA or ROCm if you build the engine with them (see below).

## Download

Get the `.deb` or the `.AppImage` from the [latest pre-release](https://github.com/julyhq/july/releases). Check what you downloaded against the `SHA256SUMS` file on the release, for example `shasum -a 256 -c SHA256SUMS --ignore-missing`.

```bash
sudo apt-get install ./path/to/the-downloaded-package.deb
```

or, for the AppImage:

```bash
chmod +x ./path/to/the-downloaded.AppImage
./path/to/the-downloaded.AppImage
```

## Build from source

Prerequisites:

- Node.js 20 or later, and Yarn 4.5.3 through Corepack: `corepack enable`
- Rust through [rustup](https://rustup.rs/). The version is pinned in `rust-toolchain.toml` and installed automatically.
- Make, CMake and Ninja
- The Tauri system libraries. On Debian and Ubuntu, the ones July's CI installs are:

```bash
sudo apt update
sudo apt install -y libglib2.0-dev libatk1.0-dev libpango1.0-dev libgtk-3-dev \
  libsoup-3.0-dev libwebkit2gtk-4.1-dev librsvg2-dev libfuse2 libappindicator3-dev
```

- For the default Vulkan engine: the Vulkan SDK, including its shader compiler (`glslc`). The distribution's Vulkan headers can be too old; CI installs the LunarG SDK.

Then:

```bash
git clone https://github.com/julyhq/july
cd july
make dev
```

`make dev` installs dependencies, builds the core packages and the llama.cpp engine, and launches the app. The first engine build takes a while; later builds reuse its cache. `make build` makes a production build.

## Choosing GPU backends

The engine is compiled with the GPU backends you choose, using the `JAN_ENGINE_VARIANT` variable. The default is `vulkan`, which works on NVIDIA, AMD and Intel GPUs. A variant is a list of backends joined by `-`:

| Variant | Backends |
|---|---|
| `vulkan` (default) | Vulkan |
| `cuda12` or `cuda13` | CUDA and Vulkan. Needs the matching CUDA toolkit on `PATH` |
| `rocm` | HIP and Vulkan. Needs ROCm/HIP |
| `cpu` | CPU only |

For example:

```bash
make dev JAN_ENGINE_VARIANT=cuda13
```

Vulkan stays in the CUDA and ROCm variants as a fallback, for when the vendor runtime is missing or too old. After July starts, check **Settings** > **Hardware** > **GPUs**: your GPU is listed there with the API it uses, and you can turn it on or off.

## Unsigned test builds

Pull requests that carry the `ci:build` label build unsigned apps for macOS, Windows and Linux in GitHub Actions and upload them as workflow artifacts. They are for testing only: they aren't signed, and the in-app updater is off.

## Flatpak

The repository has a Flatpak manifest (`flatpak/io.github.julyhq.July.yml`, app ID `io.github.julyhq.July`), but it is not buildable yet and July is not on Flathub.

## Where July keeps your data

```bash
~/.local/share/July/data
```

This follows `XDG_DATA_HOME` when you set it. July's settings file, which records the data folder's location, is next to it in `~/.local/share/July`. See [Data folder](Desktop-Data-Folder). July uses its own folders. It reads Jan's only to detect Jan and to run an [import from Jan](Desktop-Import-From-Jan) that you start.

## Uninstall

Remove the package or the AppImage you installed, then, optionally, your data. This is permanent, so back up anything you need first:

```bash
rm -rf ~/.local/share/July
```
