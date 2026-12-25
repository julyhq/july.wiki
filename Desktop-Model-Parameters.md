# Model settings

Model settings control how a model loads and how it responds. The names and descriptions on this page are the ones July shows in the app.

There are two places to change them:

- **Per-model settings**: the gear icon next to a model under **Settings** > **Model Providers**. These apply to that model whenever it loads.
- **Sampling controls**: the sampling button in the chat input. These apply to your conversation, and can override the model's defaults.

Settings for the engine as a whole are on the [Local AI engine](Desktop-Local-Engine-Llama-Cpp) page.

## Per-model settings

| Setting | What it does |
|---|---|
| **Context Size** | Size of the prompt context. Leave it empty to auto-fit when Fit is on. |
| **GPU Layers** | Model layers to keep in VRAM. Leave it empty for automatic, VRAM-aware offload. `-1` is auto, `-2` offloads all layers and `0` is CPU only. |
| **Temperature**, **Top K**, **Top P**, **Min P**, **Repeat Last N**, **Repeat Penalty**, **Presence Penalty**, **Frequency Penalty** | Default sampling values for the model, applied on load. The assistant's settings can override them. See below for what each does. |
| **Custom Jinja Chat template** | A built-in template name, an inline template, or an absolute path to a `.jinja` file. |
| **Grammar** | A GBNF grammar that constrains the output: an inline grammar or an absolute path to a `.gbnf` file. |
| **Keep all Experts in CPU** | For Mixture of Experts (MoE) models, keeps all expert weights in CPU memory (when a GPU is used). |
| **Number of MoE weights in the CPU** | Keeps the MoE weights of the first N layers in CPU memory. |
| **Number of dense FFN weights in the CPU** | Keeps the dense feed-forward weights of the first N layers in CPU memory. For dense models. |
| **MoE expert GPU cache (MiB)** | Experimental. GPU memory used to cache the MoE experts that are kept in the CPU. |
| **MoE cache misses computed on the CPU** | Experimental. Once that cache is full, the share (0 to 1) of misses the CPU computes from its own copy of the experts. |
| **Override Tensor Buffer Type** | Overrides the tensor buffer type for the model. |
| **Disable KV Offload** | Keeps the KV cache off the GPU. |
| **Batch Size** | Logical maximum batch size for processing prompts. Default 2048. |
| **Load Mode** | How the model's weights are read into memory. *Inherit global* uses the engine-wide setting; any other choice, including Auto, overrides it for this model. |
| **Reasoning** | Use reasoning (thinking) in the chat. `auto` detects it from the chat template. |

## Sampling controls

Sampling settings decide how the model picks each next word.

| Setting | What it does |
|---|---|
| **Temperature** | Controls response randomness. Higher is more random. |
| **Top P** | Nucleus sampling threshold. Higher values allow more diverse word choices. |
| **Top K** | Samples from the top K most likely tokens. 0 disables it. |
| **Min P** | Minimum relative probability for a token to be considered. |
| **Repeat Penalty** | A multiplicative penalty for repeated tokens (llama.cpp style). 1.0 disables it. |
| **Repeat Last N** | Number of recent tokens considered for the repeat penalty. 0 disables it. |
| **Frequency Penalty** | Reduces word repetition based on how often a word was used. |
| **Presence Penalty** | Encourages the model to introduce new topics. |
| **Stream** | Shows the response as it is generated. |
| **Max Output Tokens** | The most tokens the model may generate in one reply. |
| **Max Context Tokens** | Total token budget (input and output). Older messages are trimmed or compacted to stay within it. 0 disables trimming. |
| **Auto Compact** | When the context limit is reached, summarizes the older messages, including tool results, instead of dropping them. It reserves room for the summary first and puts it before the messages it keeps. If it can't summarize, it trims plainly and warns you. When one turn's own tool results outgrow the context, July keeps your newest question. |
| **Thinking Budget** | The most tokens the model may spend on reasoning before it is forced to answer. -1 is unlimited. |

### More samplers

These are for experimenting. They matter only for local llama.cpp models; remote providers may ignore them.

- **Mirostat**, **Mirostat Tau** (target entropy; lower is more focused) and **Mirostat Eta** (learning rate): an adaptive sampler that targets a perplexity. When Mirostat is on, it overrides Top K and Top P.
- **Typical P**: locally typical sampling. 1.0 disables it.
- **Top N Sigma**: filters by standard deviations above the highest logit. -1 turns it off.
- **Dynamic Temperature Range** and **Dynamic Temperature Exponent**: sample the effective temperature within a range around **Temperature**. A range of 0 turns it off.
- **XTC Probability** and **XTC Threshold**: the Exclude-Top-Choices sampler.
- **DRY Multiplier**, **DRY Base** and **DRY Allowed Length**: the Don't-Repeat-Yourself penalty. A multiplier of 0 disables it.
- **Ignore EOS**: continues past the end-of-sequence token.
- **Sampler Order**: the order the samplers run in, comma-separated, for example `top_k,typ_p,top_p,min_p,xtc,temperature`. Empty uses the default.
- **Backend Sampling**: samples on the model backend.

### Constraining the output

- **Grammar (GBNF)** constrains generations to a grammar. It is ignored while tools are enabled, and it takes precedence over JSON Schema.
- **JSON Schema** constrains the output to valid JSON that matches a schema. It is ignored if a grammar is also set.

## Choosing values

There is no single best setting, so change one value at a time and compare.

- For focused, consistent answers, lower **Temperature**.
- For more varied or creative writing, raise **Temperature**.
- If a model repeats itself, raise **Repeat Penalty** a little, or use the DRY settings.
- If you run out of memory, lower **Context Size** or **GPU Layers**.
- If responses are slow and you have spare GPU memory, raise **GPU Layers**.
