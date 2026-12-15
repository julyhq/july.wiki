# Model management

This page shows how to add and remove models in July.

## Local models

Local models run on your computer with [llama.cpp](https://github.com/ggml-org/llama.cpp), in a format called GGUF. (On Apple Silicon, July can also run [MLX](Desktop-Local-Engine-Mlx) models.) They use your computer's memory and processor, so choose models that fit your hardware. See the requirements for [macOS](Desktop-Install-Mac#requirements), [Windows](Desktop-Install-Windows#requirements) and [Linux](Desktop-Install-Linux#requirements).

### Download from the Hub

The **Hub** searches Hugging Face for models.

1. Open the **Hub** from the left sidebar.
2. Search by name, or paste a Hugging Face model ID such as `org/model-name-GGUF`. You can sort by **Newest** or **Most downloaded**.
3. Open a model to see its details and **Variants** (quantizations).
4. Click **Download**.

Each model shows how well it is expected to run on your hardware: **Fits**, **May be slow**, or **Won't fit**.

Some models need a Hugging Face token. Enter yours under **Settings** > **General** > **HuggingFace Token** first. See [Settings](Desktop-Settings#hugging-face-token).

If a download fails, July shows an error. Start it again from the Hub.

### Import a file you already have

Open **Settings** > **Model Providers** > **llama.cpp** and click **Import**, then choose a GGUF file. July links to the file where it is and does not copy it. For MLX models, use the [MLX settings](Desktop-Local-Engine-Mlx).

### Delete models

Click the trash icon next to a model and confirm. To remove every downloaded model at once, click **Delete All** in the Models section of **Settings** > **Model Providers** > **llama.cpp**. July shows how much disk space this frees before you confirm. This can't be undone.

## Cloud models

July can also use models from cloud providers. Go to **Settings** > **Model Providers**, choose a provider and enter your API key. Your messages are then sent to that provider; see [Privacy](Desktop-Privacy).

- [OpenAI](Desktop-Remote-Models-Openai)
- [Anthropic](Desktop-Remote-Models-Anthropic)
- [Google](Desktop-Remote-Models-Google)
- [Groq](Desktop-Remote-Models-Groq)
- [Mistral](Desktop-Remote-Models-Mistralai)
- [OpenRouter](Desktop-Remote-Models-Openrouter)
- [Azure OpenAI](Desktop-Remote-Models-Azure)
- [Hugging Face](Desktop-Remote-Models-Huggingface)
- [Custom endpoint](Desktop-Remote-Models-Custom-Endpoint)
