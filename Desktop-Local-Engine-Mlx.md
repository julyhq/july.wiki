# Local AI engine (MLX)

MLX is an inference engine for Apple Silicon. It uses the Metal GPU. July runs it through a local server built on [mlx-swift-lm](https://github.com/ml-explore/mlx-swift-lm), which July's MLX plugin starts and manages.

> **Warning**
>
> MLX support in July is experimental. If a model won't load, try its GGUF version with [llama.cpp](Desktop-Local-Engine-Llama-Cpp), which has the broadest model support.

## Requirements

- macOS 14 or later
- Apple Silicon (M1 or later)

MLX is for macOS only.

The MLX server is not part of a plain checkout build. To include it, build it from the repository root with:

```bash
make build-mlx-server
```

This needs Xcode (the server's README names the version CI uses). See [Install on macOS](Desktop-Install-Mac#build-from-source).

## Settings

Open **Settings** > **Model Providers** > **MLX**.

- **Auto unload model**: when on (the default), loading a new model automatically unloads the other models.

## Models

MLX models use the MLX format (not GGUF).

- **Download:** find MLX models in the [Hub](Desktop-Manage-Models).
- **Import:** click **Import** to link an MLX model that is already on your computer. July links to it in place and doesn't copy it.
- **Delete:** click the trash icon next to a model. A linked model's original files stay where they are.

## MLX or llama.cpp?

| | MLX | llama.cpp |
|---|---|---|
| Platform | Apple Silicon only | macOS, Windows, Linux |
| Model format | MLX | GGUF |
| Status in July | Experimental | The main engine |

If you're unsure, start with llama.cpp.
