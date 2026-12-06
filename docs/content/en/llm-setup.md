# Models Hub / API & Providers

Use this guide to choose a model, get your first reply, and decide what to change if replies are slow, cut short, or out of character. **Models Hub** manages local model files and loading. **API & Providers** manages connections and the dialogue provider. **LLM Settings** controls generation and how the built-in local engine runs.

## Choose a route

| Route | What you need | Where the request is processed |
| --- | --- | --- |
| **Local LLM** | A GGUF file and a computer that can load it. You need access to the file source to download it. | On your computer when using the built-in local model. |
| **Cloud provider** | Access to the service, an available model, and whatever the service requires to connect. | At the provider. It receives the material needed to generate the reply, such as your message and relevant conversation context. Service limits and charges may apply. |
| **External compatible server** | A running server, its Base URL, and a model identifier. | On whichever server the Base URL points to, whether on your computer or remote. |

This choice applies to dialogue. Voice and image generation have their own settings. For your first test, use one model and one short text message.

## Models Hub — choose and download a model

Open **Models Hub → Recommendations**. Start with a dialogue or roleplay model. **Popular** lists popular GGUF models, **Search** helps you find a particular family, and **Favorites** keeps models you have shortlisted. Filters narrow the list by size or use case. Open the model description to check its intended use, languages, and limitations. A popular model may still be a poor fit for your characters or your hardware.

<figure class="doc-shot"><a href="assets/models_hub_recommendations.png" aria-label="Open full-size screenshot — Model recommendations"><img src="assets/models_hub_recommendations.png" loading="lazy" decoding="async" alt="Model recommendations"></a><figcaption>Model recommendations</figcaption></figure>

**Model size** labels such as 7B describe the number of parameters. They do not tell you how many gigabytes the file uses. **Quantization** is the compression variant. A label such as `Q4_K_M` identifies one variant of the model. A smaller file is generally easier to fit in memory, but it may change response quality. For a first run, choose a manageable variant, then compare it with a larger one if you have room. Allow memory for the conversation as well as the model.

<figure class="doc-shot"><a href="assets/models_hub_choosing_quant.png" aria-label="Open full-size screenshot — Available variants of the selected model"><img src="assets/models_hub_choosing_quant.png" loading="lazy" decoding="async" alt="Available variants of the selected model"></a><figcaption>Available variants of the selected model</figcaption></figure>

Choose a variant and let the download finish. If it stalls, check disk space and access to the file source. Open **My Models** afterward. If you already have a GGUF, point the app to its folder and refresh. **Open** opens the current folder, **Change Directory** selects another, **Default** restores the standard folder, and **Refresh** scans the folder again. The filter can match a name, filename, or quantization label.

<figure class="doc-shot"><a href="assets/models_hub_downloading_model.png" aria-label="Open full-size screenshot — Download progress in Models Hub"><img src="assets/models_hub_downloading_model.png" loading="lazy" decoding="async" alt="Download progress in Models Hub"></a><figcaption>Download progress in Models Hub</figcaption></figure>

## Models Hub — load and verify the model

1. Under **My Models**, select your file and click **Load VRAM**. This loads it using your current setup. The button label alone does not tell you how much of the model was actually placed in GPU memory.
2. Wait for the ready state. A downloaded model file is still separate from a running model. If the selected backend's engine is missing, open **LLM Settings → Advanced**, check your backend choice, and install or update the engine for it.
3. Check that the dialogue uses **Local LLM**, then send a new short message. A greeting can be stored in the card. The test passes when the character gives a fresh reply after your message.

<figure class="doc-shot"><a href="assets/models_hub_my_models.png" aria-label="Open full-size screenshot — A downloaded model in My Models"><img src="assets/models_hub_my_models.png" loading="lazy" decoding="async" alt="A downloaded model in My Models"></a><figcaption>A downloaded model in My Models</figcaption></figure>

<figure class="doc-shot"><a href="assets/models_hub_model_ready.png" aria-label="Open full-size screenshot — A loaded model ready for dialogue"><img src="assets/models_hub_model_ready.png" loading="lazy" decoding="async" alt="A loaded model ready for dialogue"></a><figcaption>A loaded model ready for dialogue</figcaption></figure>

**Unload** stops the loaded model and frees memory. Deleting the model file frees disk space; verify the filename before confirming. **Autostart** lets the app start the local model when a request needs it. For your first test, load it manually so you can see the ready status. If you set a default model, check which one starts the next time you need local dialogue.

### Benchmark — measure the part you want to speed up

**PP** measures how fast the model processes incoming text, including history. That affects the wait before a reply starts. **TG** measures how fast the model produces new text. Compare runs with the same model, input size, and other settings. Change one option at a time, such as GPU Layers. After finding a faster setting, test it in a real conversation. The benchmark measures performance; you still need to judge the reply yourself.

Select the downloaded file in **Model**. **Prompt Tokens** sets how long the test input is; **Generation Tokens** sets how much new text the test attempts to generate. Start with the same values for every run. The backend, GPU layers, selected GPU and split shown in Benchmark are useful checks of what you are comparing. Distinguish the last saved result from the result of the run you just measured.

<figure class="doc-shot"><a href="assets/models_hub_benchmark_starting.png" aria-label="Open full-size screenshot — Benchmark setup"><img src="assets/models_hub_benchmark_starting.png" loading="lazy" decoding="async" alt="Benchmark setup"></a><figcaption>Benchmark setup</figcaption></figure>

<figure class="doc-shot"><a href="assets/models_hub_benchmark_finished.png" aria-label="Open full-size screenshot — Benchmark results"><img src="assets/models_hub_benchmark_finished.png" loading="lazy" decoding="async" alt="Benchmark results"></a><figcaption>Benchmark results</figcaption></figure>

## API & Providers — connect a provider and select a model

1. In **Settings → API & Providers**, choose the service under **Conversation Method**. Options include Mistral AI, Open AI, OpenRouter, Anthropic, Google Gemini, DeepSeek, Grok, Qwen, Z.AI, Local LLM and Player2. Model names, availability and pricing depend on the service and your account.
2. **API Token** is the key used to authenticate with the selected service. Paste the key from the service's dashboard into the matching provider field. The eye button shows or hides the value. In **Open AI** mode a key may be optional for a compatible server that does not require authentication. For Player2, follow the separate connection flow shown by the app.
3. **Base URL** is the API base address for an OpenAI-compatible server. Use the address supplied by the service or server, including its path and port where specified. A marketing page or web chat URL is not the API address. This setting serves a different purpose from the built-in engine's **Server Endpoint** under LLM Settings.
4. **Model**, **Fetch via API**, and **Custom Name**. Select a model from the list, or fetch the catalogue where the button is available. If model selection uses **Custom Name**, enter the exact identifier accepted by the provider. Seeing a model in the catalogue does not prove that your account can generate with it. Editing a model in **All Provider Model Presets** does not change the active provider selection.
5. A character can have its own **Dialogue Provider**. Check it if the conversation uses a different service from the one you selected globally. Test with one short message in a fresh chat.

<figure class="doc-shot"><a href="assets/api_settings.png" aria-label="Open full-size screenshot — Provider settings and model selection"><img src="assets/api_settings.png" loading="lazy" decoding="async" alt="Provider settings and model selection"></a><figcaption>Provider settings and model selection</figcaption></figure>

Keep keys out of screenshots and support requests. If a cloud reply fails, check in this order: active provider, Base URL for a compatible server, credentials, exact model identifier, and your access or quota. If the catalogue loads but a reply fails, test a model you know the account can generate with.

## LLM Settings → General — length and style

A token is a piece of text. It can be a short word, part of a word, or punctuation. Token counts are not word counts. Save a working configuration as a **Preset** before experimenting. Selecting a preset applies it. **Save** overwrites the selected preset, **New** saves a separate copy, and **Rename** and **Delete** manage user presets. The Default preset cannot be renamed or deleted.

<figure class="doc-shot"><a href="assets/llm_settings_general_1.png" aria-label="Open full-size screenshot — General language-model settings"><img src="assets/llm_settings_general_1.png" loading="lazy" decoding="async" alt="General language-model settings"></a><figcaption>General language-model settings</figcaption></figure>

| Setting | What it changes and when to adjust it |
| --- | --- |
| **Context Size** | Sets the budget for history and other context used in a request. Consider increasing it if problems only occur late in long chats. A larger local context uses more memory. **Unlimited**, if available, cannot remove the limits of the model or provider. |
| **Max Tokens** | Caps new generation. Raise it when replies stop mid-sentence and appear to hit the cap. A supported reasoning model can spend some of that budget before its visible answer. |
| **Reasoning Effort** | Sets the reasoning budget where supported. **Off**, Low, Medium, and High give different budgets. More effort can increase wait time. Start with the existing setting for everyday dialogue, then change it for a specific task. |
| **Temperature** | Controls how varied the next choices are. Try a small decrease if replies disregard the scene, or a small increase if they sound too similar. Compare using the same message. |
| **Top-P** | Limits the selection of continuations by their combined probability. A lower value narrows the choices. Change it separately from Temperature. If you use local Min-P, the interface recommends Top-P = 1 to avoid applying another cut through this basic filter. |
| **Frequency Penalty** | Penalizes fragments in proportion to how often they appear. Try it for persistent repetition. A high setting may discourage terms that are actually needed. |
| **Presence Penalty** | Applies a penalty based on whether a fragment has appeared at all. It can encourage variety. Reduce it if the model abandons the current subject too readily. |

A provider or model can ignore an unsupported option or enforce its own range. Check whether the option applies before treating it as broken. Compare several replies to the same message because one reply can vary even when the settings stay fixed.

## LLM Settings → Advanced — local execution

Use this tab when a model does not fit in memory, is slow to start answering, or needs a specific capability. Startup settings take effect when the local server is stopped and started again. **Restart server** can interrupt a running generation. Finish your current test and keep a working preset before experimenting.

<figure class="doc-shot"><a href="assets/llm_settings_advanced_1.png" aria-label="Open full-size screenshot — Advanced settings and the selected setup"><img src="assets/llm_settings_advanced_1.png" loading="lazy" decoding="async" alt="Advanced settings and the selected setup"></a><figcaption>Advanced settings and the selected setup</figcaption></figure>

| Setting | How to use it |
| --- | --- |
| **Server Endpoint** | Network address and port for the built-in local engine. Keep it as it is if local startup works. Only change it for a specific reason such as a port conflict. Cloud connections use their own settings. |
| **Compute Device / Backend Variant** | CPU runs on the processor; GPU enables graphics acceleration. CUDA targets compatible NVIDIA hardware, HIP targets compatible AMD hardware, Vulkan is another supported option where available, and SYCL can be used if the build offers it for your hardware. Check that the engine detects the device. |
| **Engine version / Check / Update** | Check identifies whether the selected engine is available; the version shows what is installed. Install or update to obtain the engine for the chosen backend. If the app offers **Copy Diagnostics**, review the contents before sending them to support. |
| **CUDA runtime** | Selects the runtime for the CUDA backend. Keep the standard choice when it works. A newer runtime can need a newer driver. Check the engine and reload the model after switching. |
| **Inference GPU / Split across GPUs** | Choose a specific GPU, an automatic split, or an even split among the available GPUs. Manual shares such as `60, 40` are useful when you have multiple cards and want to control the distribution. |
| **KV Cache Type** | Controls the working context cache, not your saved conversations. `f16` uses more memory, `q8_0` saves some, and `q4_1` or `q4_0` compress further. After changing it, test a long scene for coherence and stability. |
| **Flash Attention / MLock** | Flash Attention can improve context processing on a supported setup. The app can enable it automatically for a quantized cache. MLock tries to keep model data in RAM if the operating system allows it. A lock warning alone does not mean loading failed; check the model status. |
| **Enable Thinking/Reasoning Mode** | Turn it on for a compatible local model when you need reasoning. Restart the server after changing the mode, and use **Reasoning Effort** to set the budget. |

<figure class="doc-shot"><a href="assets/llm_settings_advanced_2.png" aria-label="Open full-size screenshot — Additional execution settings"><img src="assets/llm_settings_advanced_2.png" loading="lazy" decoding="async" alt="Additional execution settings"></a><figcaption>Additional execution settings</figcaption></figure>

| Setting | How to use it |
| --- | --- |
| **GPU Layers** | Controls how many model layers are placed in GPU memory. Reduce it if you run out of VRAM. A partial offload can make the model fit; speed depends on your hardware. |
| **CPU MoE Layers** | Keeps some MoE model work in CPU memory. `0` disables the override. Use it only when you need to fit an MoE model. Moving too much work to the CPU can slow processing of long input. |
| **Prompt Batch Size** | Groups incoming tokens for processing. It is not reply length. If memory is tight, try a lower batch size. If there is headroom, compare throughput on the same input in Benchmark. |
| **CPU Threads** | Sets the number of CPU threads where applicable. `0` uses automatic selection. If tuning it manually, compare with Auto under the same test. More threads do not guarantee higher speed. |
| **Custom Arguments / Parsed Arguments** | Adds extra startup options and previews how the app read them. Leave this blank for everyday use. If loading fails right after adding an argument, remove it and retest the working configuration. |

### MTP Draft, Vision, and conversation formatting

- **Enable MTP draft model / Draft file / Draft max.** A compatible draft model can help speed up generation. Select a matching local draft file. **Draft max** controls how far ahead to try at each step. A larger value does not guarantee acceleration; compare with draft mode off.
- **Enable mmproj / mmproj file.** The matching projector lets a compatible model **understand input images**. Select the file meant for that model and verify with one image. Drawing pictures for messages uses [separate settings](#/course-image-generation).
- **Chat Template.** Formats instructions and speaker turns for the model. Start with **Auto**. Choose a template manually if you know the model’s required format and observe a role or message-boundary issue.
- **Stop Tokens.** End generation when a specified sequence appears. Use a known end marker for the model. An ordinary word is likely to cut off valid responses.

<figure class="doc-shot"><a href="assets/llm_settings_advanced_3.png" aria-label="Open full-size screenshot — Advanced generation controls"><img src="assets/llm_settings_advanced_3.png" loading="lazy" decoding="async" alt="Advanced generation controls"></a><figcaption>Advanced generation controls</figcaption></figure>

### Advanced samplers — tune the text after the model works

**Enable Advanced Samplers** makes the advanced controls available for a supported local configuration. Save a working preset, then try one small change and compare several replies to the same request. **Reset** restores the values for this group of controls.

<figure class="doc-shot"><a href="assets/llm_settings_advanced_4.png" aria-label="Open full-size screenshot — Fine controls for reply variation"><img src="assets/llm_settings_advanced_4.png" loading="lazy" decoding="async" alt="Fine controls for reply variation"></a><figcaption>Fine controls for reply variation</figcaption></figure>

| Setting | What changes |
| --- | --- |
| **Min-P** | Filters very unlikely continuations relative to the most likely one. A higher value removes more unexpected choices. Reduce it if dialogue becomes too uniform. |
| **Dynamic Temperature Min / Max** | Sets the lower and upper temperature bounds. The lower bound limits how narrow the choices can become, and the upper bound limits their spread. Keep the minimum at or below the maximum. |
| **XTC Probability / Threshold** | Probability controls how often the sampler attempts to drop some expected options. Threshold sets the probability cutoff for candidates eligible for that step. Reduce its influence if the prose becomes forced. |
| **DRY Multiplier / Base / Allowed Length** | Multiplier controls the penalty for repeating sequences and `0` turns it off. Base controls how quickly the penalty grows with repeat length. Allowed Length lets short matches pass without this penalty. For looping replies, try the multiplier first. |

## If something fails, start with the symptom

| What you see | Check first |
| --- | --- |
| Download finished, but no new reply | **My Models → Load VRAM**, engine readiness, and **Local LLM** as the dialogue provider. |
| Model runs out of memory | A smaller GGUF or another quantization, then a smaller context and fewer GPU layers. Change one thing at a time. |
| Long wait before the first words | Try a short conversation, then compare PP and context length. If the wait only occurs with reasoning, try a lower budget. |
| The reply starts and then cuts off | Check Max Tokens and accidental Stop Tokens. On cloud, check service limits. |
| The provider rejects a request | Match the provider, endpoint, key and model to your actual access. Check any character-specific provider setting. |
| Reply repeats itself or drifts out of character | Check card instructions, template and context first. Then test one generation parameter such as Temperature or a repetition penalty. |

When you find a stable setup, save it as a separate preset. For a practical comparison of replies in the same scene, see [Get the reply you want](#/better-replies). For terminology used by the local engine, see the [llama.cpp server documentation](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md).
