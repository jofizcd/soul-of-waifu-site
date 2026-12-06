# Personas — define your role in the conversation

A persona describes **the role you play**. The character card defines who replies to you. The persona tells that character who they are talking to. Mara from the [Character Editor guide](#/character-creation) stays an orbital station mechanic. With one persona, you meet her as a new inspector. With another, you can speak as a technician she has known for years.

Use a persona for information that matters across turns: your name, role, relationship to the crew, or circumstances the other character should take into account. For an ordinary conversation, one saved persona with a name is a good starting point.

## 1. Create a persona in Workshop

1. Open **Workshop → Personas**.
2. Select **New persona** and enter the name you want the character to use. For this example, enter **Ivo**.
3. In **Persona description & biography**, add the facts that matter to the other character. Optionally upload a profile picture or enter an avatar URL. The avatar is optional. The app suggests a square 256 × 256 image.
4. Select **Save** and check that the persona appears in the library. To revise it later, select its name in the list and save again.

<figure class="doc-shot"><a href="assets/user_personas.png" aria-label="Open full-size screenshot — Persona profile in the editor"><img src="assets/user_personas.png" loading="lazy" decoding="async" alt="Persona profile in the editor"></a><figcaption>Persona profile in the editor</figcaption></figure>

### Write the details the scene will use

For a first scene, cover three things: **who you are**, **how you know the other character**, and **what they should know before you speak**.

> Ivo is a new dock inspector. This is his first visit to the station, and he has never met Mara. His pass gets him into the hangar, but he needs a mechanic to accompany him to the damaged lift.

That description gives Mara a reason to introduce herself and offer an escort. “Ivo is already friends with Mara” would create a different starting point. Put only facts you want to be established in the scene. Write one-off actions, such as “Ivo holds out his pass,” in the current message. If the access rule applies to everyone in the setting, put it in a [lorebook](#/course-lorebooks) so it can be reused.

The persona name can fill the `{{user}}` macro in a card. “Welcome, {{user}}” can become “Welcome, Ivo.” A greeting written as “Welcome, Alex” already contains a fixed name and will not be changed by selecting Ivo. The description can also be part of the model request. Fictional, scene-relevant details are usually sufficient for roleplay.

## 2. Select the persona in chat

1. Open Mara’s chat and use the persona selector near the message composer. Search by name or description if the list is long.
2. Select Ivo and check the confirmation that the persona changed. If you need a new role, the picker can take you to the Personas editor.
3. Send a message where the role matters: “I’m the new dock inspector. Who can accompany me to the lift?” A useful answer treats you as a newcomer and takes the escort requirement into account. The model does not need to repeat the biography word for word.

<figure class="doc-shot"><a href="assets/user_personas_chat.jpg" aria-label="Open full-size screenshot — Persona selection during a conversation"><img src="assets/user_personas_chat.jpg" loading="lazy" decoding="async" alt="Persona selection during a conversation"></a><figcaption>Persona selection during a conversation</figcaption></figure>

## 3. Choose between the chat, the default, and the card binding

- **In a particular chat**, select a persona manually when you want to play that exchange as someone else.
- **In the Personas editor**, use **Set as default** for the profile you normally want to start with. Check the active persona in chat whenever a specific role matters.
- **In a character card**, use **Bindings & Media → User Persona** to associate a role with that character. For example, you can design Mara for a story with Ivo. After changing the binding, open the relevant conversation and check the persona shown there.

Switching roles mid-scene leaves earlier messages in the conversation. To compare two personas under the same conditions, open a fresh chat with each persona and use the same opening situation.

## If the character gets your role wrong

Check the active persona, then read the card and the beginning of the conversation for a fixed name or a conflicting fact. Reduce the persona to a few relevant details and retest in a fresh chat. If Mara speaks for Ivo even though you want to control him, add a rule to the [system prompt](#/course-system-prompt): “Leave Ivo’s decisions and actions to the player.” The persona supplies the player’s identity. The narration rule tells the model who controls their actions.
