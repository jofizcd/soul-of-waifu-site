# Chat

In Chat, you can talk to a character, try another reply, or take the same scene in two different directions. We will continue the example with Mara and Ivo. Ivo shows his pass and suggests opening the damaged lift. Use the same scene to see when to regenerate Mara’s reaction, branch from Ivo’s decision, or set a temporary rule.

## Start a conversation or return to an existing one

Open a character from **Main Hub** and select a conversation. Use **New chat** for a new story. If the app offers to carry over a summary or chat memory, decide what should follow you into the new conversation. A summary gives the new story an account of earlier events. Copying Soul Memory carries over the memory accumulated in the current chat. These are separate choices and can depend on what the current conversation contains.

Before sending, check the selected **persona** and **dialogue provider**. The first greeting can come from the character card. A new reply after your message confirms that the model is working. If you have not connected a model yet, see [First Launch](#/quick-start).

## Decide what you want to change

| Goal | Action |
| --- | --- |
| Get a different reaction from Mara to the same suggestion | **Regenerate** her reply. Use the variant arrows if several responses are available. |
| Let Ivo make a different choice while keeping the original story | Use **Branch dialogue** from the point where the paths diverge. |
| Resume the current chat from an earlier message and discard everything after it | Use **Continue from here**. Check the confirmation and the number of messages that will be removed. |
| Fix a name, typo, or sentence | Use **Edit** on that message. If later replies rely on the original wording, consider revisiting that exchange in a branch. |
| Give the model guidance for a turn or a scene | Use a **Story directive** or a **Current Chat Note**. |

## Use the message menu and compare replies

Open the menu on the message you want to work with. Actions depend on the message. **Copy** puts the text on your clipboard, **Edit** changes the message, and **Translate** helps you read it in another language. Speaking a reply and generating a picture use the separate [voice](#/tts) and [image generation](#/course-image-generation) settings.

<figure class="doc-shot"><a href="assets/chat_page_message_menu.png" aria-label="Open full-size screenshot — Actions available on a message"><img src="assets/chat_page_message_menu.png" loading="lazy" decoding="async" alt="Actions available on a message"></a><figcaption>Actions available on a message</figcaption></figure>

Choose **Regenerate** on Mara’s reply if Ivo’s question is fine but her response does not fit the role. When more than one reply is available, the arrows near the response let you compare variants. Keep the variant you want the story to continue from.

<figure class="doc-shot"><a href="assets/chat_page_regenerate_message.png" aria-label="Open full-size screenshot — Regenerating a character reply"><img src="assets/chat_page_regenerate_message.png" loading="lazy" decoding="async" alt="Regenerating a character reply"></a><figcaption>Regenerating a character reply</figcaption></figure>

**If you regenerate an earlier reply, read the confirmation:** later messages may be deleted. Create a branch first if you need to keep both continuations. **Continue from here** also removes messages after the selected point in the current chat. Use it when you intend to discard that continuation.

## Create a branch and keep both paths

Choose the message after which the stories should diverge. For example, Mara asks whether Ivo will show his pass. Branching from her question lets you explore what happens if he refuses while retaining the original conversation where he agreed. Open the message menu and choose the branch action. The screenshot shows the menu offering to start a separate branch from a named message.

<figure class="doc-shot"><a href="assets/chat_page_open_new_branch.png" aria-label="Open full-size screenshot — Opening a branch from the chat menu"><img src="assets/chat_page_open_new_branch.png" loading="lazy" decoding="async" alt="Opening a branch from the chat menu"></a><figcaption>Opening a branch from the chat menu</figcaption></figure>

If **New branch Soul Memory** appears, choose one of the following:

- **Start clean** when the branch should not carry forward the facts, topics, and diary of the current chat. This does not erase the character’s shared memory.
- **Copy from current** when the facts accumulated in this conversation are useful in the new path. If you are replaying an event that has already been saved, decide whether you want the branch to remember that event.

<figure class="doc-shot"><a href="assets/chat_page_new_branch.png" aria-label="Open full-size screenshot — Memory options for the new branch"><img src="assets/chat_page_new_branch.png" loading="lazy" decoding="async" alt="Memory options for the new branch"></a><figcaption>Memory options for the new branch</figcaption></figure>

Open the branch and check that its last messages match the point you chose. Continue from there. When you want to return to the first outcome, select the original conversation from your chat list.

## Guide a scene with notes or a one-turn directive

Open **Author’s Notes**. **Global Notes** apply to all conversations. Use them for a general preference, such as “Keep spoken lines separate from actions.” **Current Chat Note** applies to one conversation. For example, write “The lift remains broken until the team finds the diagram.” Save the note, test the next reply, and remove or revise it when the condition expires.

**Depth** controls how far back in the conversation the note is placed. **0** places it at the end of the context, before generation. **1–3** places it a few turns back. A higher number places it deeper as background context. Check the note’s wording before changing Depth. Placement alone cannot guarantee that the model follows it.

<figure class="doc-shot"><a href="assets/chat_page_author_notes.png" aria-label="Open full-size screenshot — Author’s Notes for the current conversation"><img src="assets/chat_page_author_notes.png" loading="lazy" decoding="async" alt="Author’s Notes for the current conversation"></a><figcaption>Author’s Notes for the current conversation</figcaption></figure>

For guidance tied to **one message**, use the **Story directive** near the composer. For example, “Have Mara ask where Ivo got the pass before anything else.” The directive is attached to the message you send and is included again if you regenerate its reply. If an old direction still affects regeneration after you clear the chat note, check the directive on the message itself.

## If the conversation goes off course

- **One reply feels wrong.** Compare another variant. If every variant misses the same fact, state it more clearly in the message or a [lorebook](#/course-lorebooks).
- **The model takes actions for you.** Check the [system prompt](#/course-system-prompt), any note, and earlier examples. Try “Leave Ivo’s decisions and actions to the player” in a fresh chat.
- **The branch knows something you wanted to replay.** Check whether you copied current-chat memory and consider character-wide memory. Compare with a fresh branch without copying the conversation’s memory.
- **There is no reply at all.** Check that the selected local model is ready or the provider responds. Start with [model setup](#/llm-setup) before changing the character card.

When text chat works, you can [configure voice and calls](#/tts), [track state with variables](#/course-custom-variables), or [review what the character retained in Soul Memory](#/course-soul-memory).
