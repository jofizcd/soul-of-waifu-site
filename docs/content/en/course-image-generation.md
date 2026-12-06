# Image Generation

Soul of Waifu can illustrate a message in chat. The language model helps turn the scene into a description; a separate image generator produces the picture. First verify the generator with a short test, then try it on a message. Working text chat alone does not confirm that image generation is ready.

## 1. Connect the image generator

Open the character’s **Image Generation** settings. For Automatic1111 or ComfyUI, start the corresponding server separately. Check that you can reach its interface at the expected address.

| Field | What to use |
| --- | --- |
| **Provider and API URL** | Choose the server you are running. For a server on the same computer, common addresses are `http://127.0.0.1:7860` for Automatic1111 and `http://127.0.0.1:8188` for ComfyUI. Use the actual host and port if yours differ. |
| **Model / Checkpoint** | The model that draws the picture. For Automatic1111, verify the checkpoint selected in its WebUI. |
| **API workflow (ComfyUI)** | Choose a file or paste the JSON from **File → Export Workflow (API)**. A regular UI-format save is not suitable. Verify that the workflow itself runs in ComfyUI. |
| **API key** | Enter it if your server requires one. Your dialogue key only belongs here if the relevant service also uses it for image generation. |

<figure class="doc-shot"><a href="assets/image_generating_menu.png" aria-label="Open full-size screenshot — Image-generation configuration"><img src="assets/image_generating_menu.png" loading="lazy" decoding="async" alt="Image-generation configuration"></a><figcaption>Image-generation configuration</figcaption></figure>

In this screenshot, start with the provider and address. The size controls below change the output but cannot repair a connection error. Check the address and, for ComfyUI, the workflow format first.

## 2. Test a simple image and tune the recipe

Under **Test generation**, enter one description: “A mechanic holding a flashlight beside a closed cargo lift, cold emergency lighting.” Select **Test** and wait for an image. This checks the image server independently of how the language model interprets a long scene.

<figure class="doc-shot"><a href="assets/image_generating_menu_testing_and_gallery.png" aria-label="Open full-size screenshot — Testing and the image gallery"><img src="assets/image_generating_menu_testing_and_gallery.png" loading="lazy" decoding="async" alt="Testing and the image gallery"></a><figcaption>Testing and the image gallery</figcaption></figure>

The test result is next to the prompt, with the character’s image gallery below. A visible result means you can try a message in chat. If an error appears instead, fix the connection or generator configuration before trying from the story.

| Setting | How to use it |
| --- | --- |
| **Width and Height** | Set the shape and size of the image. Larger images need more resources. The interface rounds dimensions to multiples of 64 pixels. Start with a moderate size. |
| **Steps** | Number of generation iterations. More steps usually take longer. Compare on the same scene instead of raising steps when the description is the issue. |
| **Sampler and CFG** | Sampler controls the generation method. CFG controls how strongly the generator follows the description where supported. Start with settings known to work for the chosen model or workflow. |
| **Prefix and Negative prompt** | The prefix adds a recurring instruction, such as a consistent visual style. The negative prompt describes details to avoid where the workflow supports it. |
| **LLM image-prompt instruction** | Guides the model that turns dialogue into an image description. Ask for the subject, setting, and visible action. If you get the wrong moment, inspect this instruction and the selected message. |

## 3. Generate an image from a message

In [Chat](#/chat-and-voice), choose a reply with one visible moment. For example, Mara aims her flashlight into the gap beside the cargo lift. Open that message’s menu and choose **Generate image**. Use this manual action first so you can compare the picture with the exact message.

<figure class="doc-shot"><a href="assets/chat_page_generating_image.jpg" aria-label="Open full-size screenshot — An image request in progress"><img src="assets/chat_page_generating_image.jpg" loading="lazy" decoding="async" alt="An image request in progress"></a><figcaption>An image request in progress</figcaption></figure>

The screenshot shows a request still in progress. Wait for the image or an error before requesting another one. A local language model and local image generator may use GPU memory at the same time.

<figure class="doc-shot"><a href="assets/chat_page_image_ready.jpg" aria-label="Open full-size screenshot — A generated illustration in the conversation"><img src="assets/chat_page_image_ready.jpg" loading="lazy" decoding="async" alt="A generated illustration in the conversation"></a><figcaption>A generated illustration in the conversation</figcaption></figure>

The finished illustration appears inside the conversation. Compare it with the original reply: is it the right place, subject, and action? If the image combines several moments, choose a message describing just one. In settings, inspect the **positive prompt sent to the backend** and the **last LLM request used to compose a prompt** to see where a detail was lost.

## 4. Automatic generation and troubleshooting

**Generate an image after character replies** starts image generation after each new reply and makes an additional language-model request. Enable it after a successful manual test. Cloud usage can count toward provider limits and charges; local generation can use additional GPU memory. The gallery lets you revisit results. Deleting an item there removes its file from disk.

- **The test fails:** check the server, port, model, and API workflow.
- **The test works but chat generation fails:** check the dialogue model, then try a short message with a single scene.
- **GPU memory runs out:** lower the resolution or turn off automatic generation. Retest one image manually.
- **The image misses the scene:** compare the sent prompt with the reply. Clarify the location, action, and one detail that must be visible.
