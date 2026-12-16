# Install on Windows

July has no releases yet, so there is no installer to download. Until the first release you can build it from source, or use an unsigned test build.

## Requirements

- Windows 10 or later.
- GPU acceleration for NVIDIA, AMD and Intel Arc GPUs. Without one, models run on the CPU.

## Build from source

Run the build from **Git Bash** (installed with Git for Windows). Make runs its recipes through `sh`, so a plain `cmd.exe` won't work.

You need these installed and on `PATH`:

- Node.js 20 or later, and Yarn 4.5.3 through Corepack: `corepack enable`
- Rust through [rustup](https://rustup.rs/). The version is pinned in `rust-toolchain.toml` and installed automatically.
- Visual Studio 2022 Build Tools (MSVC x64 workload and Windows SDK)
- LLVM (for `clang-cl`), Ninja and CMake
- CUDA Toolkit, only for CUDA engine builds

Then:

```bash
git clone https://github.com/julyhq/july
cd july
make dev
```

`make dev` installs dependencies, builds the core packages and the llama.cpp engine, and launches the app. `make build` makes a production build.

## Choosing GPU backends

The engine is compiled with the GPU backends you choose, using the `JAN_ENGINE_VARIANT` variable. The default is `vulkan`, which works on NVIDIA, AMD and Intel Arc GPUs. A variant is a list of backends joined by `-`:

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

Vulkan is included in the CUDA and ROCm variants as a fallback, for when the vendor runtime is missing or too old on the user's machine.

If a CUDA build fails with `nvcc fatal : Could not open output file`, the build path has passed Windows' 260-character limit. Set `JAN_ENGINE_BUILD_DIR` to a short path such as `C:\jb`, or move the checkout closer to the drive root.

After July starts, check **Settings** > **Hardware** > **GPUs**: your GPU is listed there with the API it uses, and you can turn it on or off.

## Unsigned test builds

Pull requests that carry the `ci:build` label build unsigned apps for macOS, Windows and Linux in GitHub Actions and upload them as workflow artifacts. They are for testing only: they aren't signed, and the in-app updater is off. Windows SmartScreen may warn about an unsigned installer.

## Where July keeps your data

```sh
%APPDATA%\July\data
```

See [Data folder](Desktop-Data-Folder). July uses its own folder, so it can be installed next to Jan. It reads Jan's only to detect Jan and to run an [import from Jan](Desktop-Import-From-Jan) that you start.

## Uninstall

1. Uninstall July from **Settings > Apps** if you installed it with an installer, or delete the folder you built it in.
2. Optional: delete your data. This is permanent, so back up anything you need first:

```bat
rmdir /S "%APPDATA%\July"
```
