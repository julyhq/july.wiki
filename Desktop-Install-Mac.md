# Install on macOS

Download the `.dmg` (`July_<version>_aarch64.dmg`) from the [releases page](https://github.com/julyhq/july/releases), or build July from source.

## Requirements

- macOS 13.6 or later.
- Apple Silicon (M1 or later). July's macOS builds are Apple Silicon only and models run with Metal acceleration. There is no build for Intel Macs, and they are not offered updates.
- Memory limits what you can run, and depends on quantization and context length. As a rough guide, 8 GB of RAM for 3B models, 16 GB for 7B models and 32 GB for 13B models.

## Download

1. Download the `.dmg` from the [latest pre-release](https://github.com/julyhq/july/releases). Check what you downloaded against the `SHA256SUMS` file on the release, for example `shasum -a 256 -c SHA256SUMS --ignore-missing` on macOS or Linux.
2. Open it and drag July to Applications.
3. The macOS builds are **not signed yet**, so macOS refuses to open July at first. Try to open it once, then allow it in **System Settings > Privacy & Security**.

## Build from source

Prerequisites:

- Node.js 20 or later
- Yarn 4.5.3 through Corepack: `corepack enable`
- Rust through [rustup](https://rustup.rs/). The version is pinned in `rust-toolchain.toml` and installed automatically.
- Make, CMake and Ninja
- Xcode command-line tools and the Metal toolchain: `xcodebuild -downloadComponent MetalToolchain`

Then:

```bash
git clone https://github.com/julyhq/july
cd july
make dev
```

`make dev` installs dependencies, builds the core packages and the llama.cpp engine, and launches the app. The first engine build takes a while; later builds reuse its cache. `make build` makes a production build.

## Unsigned test builds

Pull requests that carry the `ci:build` label build unsigned apps for macOS, Windows and Linux in GitHub Actions and upload them as workflow artifacts. They are for testing only: they aren't signed or notarized, and the in-app updater is off. macOS may refuse to open an unsigned app until you allow it in **System Settings > Privacy & Security**.

## Where July keeps your data

```sh
~/Library/Application\ Support/July/data
```

See [Data folder](Desktop-Data-Folder). July uses its own folder, so it can be installed next to Jan. It reads Jan's only to detect Jan and to run an [import from Jan](Desktop-Import-From-Jan) that you start.

## Uninstall

1. Quit July.
2. Delete the app you built or copied to **Applications**.
3. Optional: delete your data. This is permanent, so back up anything you need first:

```bash
rm -rf ~/Library/Application\ Support/July
```
