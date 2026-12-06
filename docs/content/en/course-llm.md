# Language models from scratch

You can take this course with no AI experience. You will learn how a reply is produced, how a model differs from a character, which local file to choose, how to run it, and what to check when something goes wrong.

## 1. What answers you in chat

When you ask the mechanic “Can we open the lift?”, Soul of Waifu prepares a request that can include her card, your role, instructions, and part of the chat. The language model generates a continuation. The app displays it as her reply. Voice playback reads the text separately, and the avatar displays the character. A face and a greeting on screen are not enough to prove the model is ready. A new reply to your message is the test.

A model learns from text examples during training. **Weights** are the saved result of training. During a normal conversation the model uses its weights to process a new request; this is called **inference**. Chatting does not rewrite the weight file. When a character remembers a recent event, the material supplied with the request is usually what changed.

## 2. Tokens and why replies vary

A **token** is a piece of text the model works with. It may be a word, part of a word, or punctuation. Russian and English versions of the same sentence can use different token counts. The model scores possible next tokens, selects one, then repeats the process. Several continuations can fit. The same question might lead the mechanic to refuse or ask for an engineer.

A persuasive reply can still be wrong. If you never said who locked the lift, the model may invent a name. Confident wording does not verify a fact. Improvisation can be useful in fiction; check a source before relying on a statement about the real world.

## 3. What the model knows right now

**Context** is the material available before a particular reply. It can include instructions, the character card, the player persona, recent turns, and relevant facts from other app features. A **context window** limits how much the model can handle at a time. Model and application settings also affect the available space. More capacity does not make every detail equally easy to recall.

Chat history is the saved conversation. A lorebook holds reusable setting facts, such as a dock access rule. Soul Memory stores separate records about the character, relationships, and events. A state variable tracks a current value, such as `lift_status = closed`. If a detail disappears, check where it was recorded and whether it could be available in the current context. See [Lorebooks](#/course-lorebooks), [Soul Memory](#/course-soul-memory), and [State Variables](#/course-custom-variables).

**Exercise.** In a fresh chat, ask “Is the lift working?” without providing any facts. In a separate chat, first say “It was working yesterday. Today it is closed pending inspection,” then ask again. Check whether the model distinguishes yesterday from today. If both facts refer to today and contradict each other, specify which one is current.

## 4. Local models, cloud services, and external servers

With the built-in local route, your computer runs the model. Once the model and required components are available, text dialogue can work without a cloud provider. Other enabled features, such as network voice synthesis, can still use the network independently. With a cloud model, the provider processes the request, including the context sent with it. Check account-specific pricing, limits, and data terms.

A compatible external server is another route. If you enter its API address, the request goes wherever that address points: your machine, another computer on your network, or a hosted service. An API field does not automatically make the setup cloud-based. Start with one route so you know which model you are testing.

## 5. How to choose a local model file

Open the recommendations or read the model description in Models Hub. For dialogue, begin with a model intended for instructions, chat, or roleplay. Base usually means a model without dialogue-specific instruction tuning. Check the stated languages and intended uses. If you will write in Russian, test a real exchange in Russian as well as reading the description.

**7B** usually means approximately seven billion parameters, not seven gigabytes. GGUF is the file format used by the built-in local engine. A label such as **Q4_K_M** identifies a quantization variant: weights are stored at reduced precision. This saves disk space and memory but can change reply quality. A bigger file does not guarantee a better fit for your character. Begin with a manageable variant and compare alternatives using the same card. [llama.cpp quantization documentation](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md).

## How a Transformer connects pieces of text

Most chat models use the Transformer architecture. **Attention** helps the model relate pieces of available text. In “The archer drew the bowstring and raised the bow,” the bowstring helps distinguish a weapon from a decorative bow. A clear fact near an ambiguous request can do more for a reply than several pages from which the model must pick out an important detail.

| Term | Plain-language meaning | What to keep in mind |
| --- | --- | --- |
| **Tokenization** | Text is split into pieces the model can process. | Different models may count the same text differently. There is no universal token multiplier for Cyrillic or emoji. |
| **Attention** | It helps associate parts of the context with the text being processed. | An old line can be overlooked, especially if later messages contradict it. |
| **Parameters** | Numbers learned during training and used to calculate the next token. | 8B is about eight billion parameters, not file size. Parameter count alone does not determine roleplay quality. |
| **Dense and MoE** | A dense model uses its main blocks for each token; a Mixture-of-Experts model routes part of the work through selected expert blocks. | Separate total parameters from active parameters. A small active count does not mean you only need room for those weights. |

## Quantization worked example: from parameters to file size

For a hypothetical 8B model, storing every weight at 16 bits would take roughly **16 decimal GB for the weights alone**. At a theoretical 4 bits, the estimate is **4 GB for the weights alone**. Real files can be larger because some weights use different precision and other data is stored alongside them. Running also takes working memory. Check the actual download size in Models Hub and verify with a loaded model and a real dialogue.

| Label | Meaning | How to compare it |
| --- | --- | --- |
| **F16 / BF16** | 16-bit ways of representing weights, usually larger than quantized versions. | Consider one if you have headroom and want a less-compressed comparison point. |
| **Q4_K_M / Q5_K_M / Q6_K / Q8_0** | GGUF variants with different schemes and precision. The digit does not mean every parameter uses exactly that many bits. | Compare variants of the same model. Start with one that fits and test whether a larger variant noticeably improves your scene. |
| **IQ, imatrix** | IQ names a family of quantization variants. An imatrix provides importance data gathered from calibration examples. The terms are not interchangeable. | Verify that your engine supports the file and test replies in your own language. |
| **UD / mixed precision** | The publisher applies different precision to different parts of the model. | Compare the actual size, compatibility, and replies rather than just the label. |
| **EXL2** | A different weight format for other engines. | Choose a compatible GGUF for the built-in Models Hub route. An EXL2 listing is not a GGUF import. |

### Weight quantization and KV cache compression solve different problems

Weight quantization comes with the model file and changes its size. KV cache type is a runtime setting that affects working memory while processing context. **Flash Attention** can optimize attention processing on supported setups; gains depend on hardware and model. **GQA**, where used by the model, lets groups of attention queries share some cached data. It is an architecture property, not a general app switch.

**Practical order:** choose a compatible file → load with a moderate context → get a reply → compare a short and a long conversation → change the setting that matches the symptom. If the weights cannot fit, start with a smaller file. If memory pressure only appears as history grows, check context and cache first. [Setting names in Soul of Waifu](#/llm-setup).

## 6. Disk, RAM, VRAM, and context

Disk space holds the downloaded file. RAM is the computer’s working memory; VRAM is memory available to the GPU. Loading also requires working space. A 5 GB file therefore does not guarantee a fit on a 6 GB GPU: some memory may already be in use, and context takes space too. On a shared-memory system, do not add RAM and VRAM as though they were independent pools. Try a smaller model, shorter context, or fewer GPU layers when memory is tight. Moving work to the CPU can increase waiting time.

The **KV cache** holds working data that helps the model continue processing context. It is separate from stored chats. A longer context raises memory requirements. Compressing the cache can save memory, but test changes on a longer conversation. Start with a moderate context and the default settings. [LLM Settings](#/llm-setup) explains the tuning controls.

## 7. Run the model before tuning its speed

In **Models Hub → Recommendations**, pick a model and a file variant. Let it download, open **My Models**, and load it. Wait for readiness and select **Local LLM** for the test chat. Send a new message. Once you get a reply, save the working configuration before experimenting. If the engine cannot see the GPU or the model will not fit, check the selected device and file size first. Change one parameter at a time. [Setup walkthrough with screenshots](#/llm-setup).

Distinguish **time until the first words** from **how quickly text appears afterward**. Benchmark calls prompt processing PP and output generation TG. Compare runs with the same model, input size, and output length while changing only the setting you are testing. Then try a real scene. A quick reply that ignores the card is a poor fit for that task.

## 8. Choose the next check

- Downloaded but no reply → check that the model is **loaded**, ready, and selected for the chat.

- Out of memory → try a smaller variant, shorter context, or fewer GPU layers.

- Long wait before the first words → compare short and long histories, then check PP and reasoning settings.

- Replies cut off → check the output limit and stop sequences.

- Text appears but the character feels wrong → start with the card and the current scene. Then try the [reply workshop](#/better-replies).

## Additional lesson: how to read a model card

Ask five questions: what was it trained for, which languages are listed, what conversation format does it expect, which inputs can it handle, and what are the distribution terms? Instruct or Chat gives a clue about intended use, but does not guarantee roleplay quality. Multimodal means support for additional input types; check which ones apply and whether a matching image component is required. Understanding an image and drawing a new one are separate tasks.

Compare sizes under a clear condition. Two models with the same parameter count can follow directions differently. Two quantizations of the same model can vary in speed and quality. Try one manageable file before downloading several large ones. Compare replies in your language, a short and a longer scene, and a simple rule versus a rule with an exception. This helps distinguish a model limitation from a card that needs revision.

## Additional lesson: engine and backend

The **model** contains weights, and the **engine** performs the computations needed to answer. A backend determines how the engine uses hardware. Soul of Waifu uses llama.cpp for its built-in local route. CPU mode uses the processor. A GPU can accelerate work when the selected backend supports it and detects it. For example, CUDA targets compatible NVIDIA devices, HIP compatible AMD devices, and Vulkan can be an option on supported systems. Availability depends on the platform, build, and drivers.

If a model runs on the CPU but will not start on the GPU, check that the engine for the selected backend is installed and the device is detected. If the device is visible but a large file does not fit, try a shorter context or fewer GPU layers. If the setup is stable, you do not need to change runtimes or advanced parameters to have your first conversation. [Engine settings walkthrough](#/llm-setup).

## Additional lesson: where context limits show up

The output limit and context are separate settings. One caps newly generated text; the other concerns how much material is available to process. In a long chat, cards, instructions, world facts, and messages share that space. Keep the requested reply short. Put an important detail early in a long scene, then repeat it briefly just before the question in another test. If the second test works more often, look at how the fact is supplied or used before assuming you need more memory.

A reasoning mode may spend some time and token budget before the visible reply. That can help with a multi-step task such as checking resources, but a short exchange may work well in the ordinary mode. If thinking makes the character wait longer or replies cut off, compare a lower budget in the same scene. See [Reasoning Effort and Max Tokens](#/llm-setup).
