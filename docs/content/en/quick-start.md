# First Launch

This guide starts when you first open Soul of Waifu 3.0.0 and ends when you verify that a character can reply. The wizard asks whether to restore a backup or start with an empty library, then lets you choose where the model will run. The local and cloud setup screens belong to separate routes. You only need to follow one.

## 1. Open the app and start setup

Open Soul of Waifu after [installation](#/installation). Read the welcome screen and continue. If the app opens directly to Main Hub, setup has already been completed. Pick a character from your library and skip to the conversation check below.

<figure class="doc-shot"><a href="assets/first_launch_1.png" aria-label="Open full-size screenshot — The welcome screen"><img src="assets/first_launch_1.png" loading="lazy" decoding="async" alt="The welcome screen"></a><figcaption>The welcome screen</figcaption></figure>

## 2. Restore your data or start with a new library

On the **Coming back?** screen, choose the restore option if you have prepared a `.sowpack` backup from 2.5.1. Select the file and let the restore finish. If you have not created a backup yet, return to the old app and follow the [migration guide](#/backups). After restoring, check a familiar character and at least one conversation before treating the move as complete.

If this is your first installation or you want a fresh library, continue without restoring. In both cases, the first check is the same: make sure the selected model can send a new reply.

<figure class="doc-shot"><a href="assets/first_launch_2.png" aria-label="Open full-size screenshot — The option to restore a backup"><img src="assets/first_launch_2.png" loading="lazy" decoding="async" alt="The option to restore a backup"></a><figcaption>The option to restore a backup</figcaption></figure>

## 3. Choose where the model will run

When setup asks where replies should come from, choose the route that fits your situation:

| If you want to | Choose |
| --- | --- |
| Run a model on your computer | The local option. You will need to download a model that fits your hardware. |
| Use a model from a remote service | A provider you can access or want to set up. The service processes the requests you send to it. |

You can configure another option later. Use one setup for your first test so you know which model should reply and where to look if something fails.

<figure class="doc-shot"><a href="assets/first_launch_3.png" aria-label="Open full-size screenshot — Choose how to run the model"><img src="assets/first_launch_3.png" loading="lazy" decoding="async" alt="Choose how to run the model"></a><figcaption>Choose how to run the model</figcaption></figure>

### Local model

Choose the local option and follow the wizard. If you want to pick a model yourself, open **Models Hub → Recommendations**. Compare the available variants by size, wait for the download to finish, then open **My Models** and load the downloaded entry. Wait for the model to be ready before you send your first message. A downloaded model is on disk and still needs to be loaded.

<figure class="doc-shot"><a href="assets/first_launch_6.png" aria-label="Open full-size screenshot — The local model setup screen"><img src="assets/first_launch_6.png" loading="lazy" decoding="async" alt="The local model setup screen"></a><figcaption>The local model setup screen</figcaption></figure>

If you are unsure which variant to choose, or the model will not load into memory, see the [Models Hub guide](#/llm-setup). It shows the download and ready states you can check against your own screen.

### Cloud provider

On the provider screen, select your service and complete the steps it shows. Depending on the provider, you may need to sign in or supply an API key. Select a model available to your account. If you are setting it up after the wizard, open **Settings → API & Providers**.

<figure class="doc-shot"><a href="assets/first_launch_4.png" aria-label="Open full-size screenshot — Provider choices in the setup wizard"><img src="assets/first_launch_4.png" loading="lazy" decoding="async" alt="Provider choices in the setup wizard"></a><figcaption>Provider choices in the setup wizard</figcaption></figure>

**Player2 in the screenshot below is one example of a provider-specific setup.** If you choose a different service, use the connection screen and instructions for that service.

<figure class="doc-shot"><a href="assets/first_launch_5.png" aria-label="Open full-size screenshot — The Player2 setup screen"><img src="assets/first_launch_5.png" loading="lazy" decoding="async" alt="The Player2 setup screen"></a><figcaption>The Player2 setup screen</figcaption></figure>

## 4. Pick a character

A starter character from the wizard is convenient for testing your setup. You can try a conversation before creating a card. If you restored a library, pick someone you already know. If you skipped the starter selection and Main Hub is empty, add a card through [Soul Hub](#/workshop-library) or [Character Editor](#/character-creation).

<figure class="doc-shot"><a href="assets/first_launch_7.png" aria-label="Open full-size screenshot — Starter character selection"><img src="assets/first_launch_7.png" loading="lazy" decoding="async" alt="Starter character selection"></a><figcaption>Starter character selection</figcaption></figure>

## 5. Send a message and check the reply

1. Open the character’s chat. The greeting you see may come from the character card.
2. Send a short new message. For example, “I’ve just arrived. What’s happening here?” One line is enough for the first test.
3. Wait for **a new character reply after your message**. That is how you know the model is responding in this conversation.

<figure class="doc-shot"><a href="assets/chat_page_empty.png" aria-label="Open full-size screenshot — The chat before sending your own message"><img src="assets/chat_page_empty.png" loading="lazy" decoding="async" alt="The chat before sending your own message"></a><figcaption>The chat before sending your own message</figcaption></figure>

<figure class="doc-shot"><a href="assets/chat_page_first_user_message.png" aria-label="Open full-size screenshot — A conversation after the first user message"><img src="assets/chat_page_first_user_message.png" loading="lazy" decoding="async" alt="A conversation after the first user message"></a><figcaption>A conversation after the first user message</figcaption></figure>

### If you see a greeting but get no new reply

- **Local setup:** in Models Hub, check that the model is loaded and ready. If loading fails, try a smaller model or check available memory using the [models guide](#/llm-setup).
- **Cloud setup:** check the dialogue provider, whether the model is available, and the wording of the error. If the service denies access, check your credentials and that your account can use the selected model.
- **After migration:** first test the current model or provider with a short message. If the old characters and chats are visible but you get no new reply, that alone does not mean the restore failed.

Once you have a reply, explore [chat and story branches](#/chat-and-voice), [set up a voice](#/tts), or [create your own character](#/character-creation).
