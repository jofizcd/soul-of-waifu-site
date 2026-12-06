# Character Editor — create a character

Open **Workshop → Character Editor** to create a character, edit a card from your library, or import an existing one. The card defines who replies, how they speak, and where the story begins. This guide takes you from a first working card to optional bindings, visuals, and state.

Our example is **Mara, a mechanic on an orbital station**. She knows the equipment, speaks in short sentences, and will not open a damaged lift before inspecting it. You can play an inspector, a technician, or a passenger. Your role can be added later with a [user persona](#/course-persona).

## 1. General Information — name, portrait, and biography

Open the editor’s character picker and select **New Character**. You can also pick an existing card from the same list. Check the name shown in the editor before making changes so you know which card you are editing.

| Field | What to enter or select |
| --- | --- |
| **Character Name** | Required. Use “Mara” for this example. You can insert the name in a greeting with `{{char}}`. |
| **Short Title / Tagline** | A short description that helps you find the character in the library, such as “Orbital station mechanic.” |
| **Avatar** | The portrait shown on the card. Choose a file if you have one. Use the same controls to replace or remove it. Attach a separate animated model in Bindings & Media. |
| **Description & Biography** | Start with facts that explain what the character does: “Mara maintains the cargo lifts. After an accident she checks every alarm twice. She knows the station well and rarely talks about herself.” |
| **Dialogue Provider** | Select what will generate replies for this character. Start with a working setup. If you switch services, make sure that provider has an available model. |

The token counter helps you track the amount of text. A few facts are enough for the first test. Add backstory when the story needs it. See [model setup](#/llm-setup) for provider and context settings.

<figure class="doc-shot"><a href="assets/character_editor.jpg" aria-label="Open full-size screenshot — Character name, portrait and description"><img src="assets/character_editor.jpg" loading="lazy" decoding="async" alt="Character name, portrait and description"></a><figcaption>Character name, portrait and description</figcaption></figure>

## 2. Personality & World — behavior and setting

Use **Personality / Character** for enduring behavior: “Mara calmly lists the risks even when pressed for time. When she lacks information, she asks before acting.” Use **Scenario / Setting** for the opening situation: “The cargo lift in Dock 7 stopped during preparations for an inspection. The inspectors arrive in ten minutes.” You can later change the situation while keeping the character.

Macros help the same card work with more than one player. **`{{char}}`** inserts the character name, and **`{{user}}`** or **`{{persona}}`** inserts the active persona’s name. The editor lists other macros with explanations. Try one macro first and check it in a fresh chat.

<figure class="doc-shot"><a href="assets/character_editor_2.png" aria-label="Open full-size screenshot — Character background and world"><img src="assets/character_editor_2.png" loading="lazy" decoding="async" alt="Character background and world"></a><figcaption>Character background and world</figcaption></figure>

## 3. Dialogues & Lines — write an opening and demonstrate the voice

- **First Message.** Give the player something to respond to. For example, “The lift is stuck again. Did you bring the wiring diagram, {{user}}?” This opening appears before the player’s first reply.
- **Alternate Greetings.** Choose **Add Greeting** for another way into the story. One greeting can start with an inspection, another with the player finding Mara in the middle of a repair. In a new chat, the player can cycle through greetings using the arrows.
- **Example Dialogues.** Demonstrate the character in a short exchange. **Insert Template** gives you the layout with `<START>`, `{{user}}`, and `{{char}}`. For “Why can’t we open it manually?”, Mara might reply, “Nobody goes in until we’ve checked the cable. Bring me the diagram.” This shows both how she talks and what she refuses to do.

<figure class="doc-shot"><a href="assets/character_editor_3.png" aria-label="Open full-size screenshot — Dialogue and greeting examples"><img src="assets/character_editor_3.png" loading="lazy" decoding="async" alt="Dialogue and greeting examples"></a><figcaption>Dialogue and greeting examples</figcaption></figure>

## 4. Save the card and test it in a chat

Save your changes and open a fresh chat. Ask **a routine question**, introduce **an unexpected problem**, and make **a suggestion the character might disagree with**. For example, offer to open the lift before checking it. Look for an identifiable voice, respect for the station’s facts, and a response that leaves the player’s next decision open.

If the opening gives you nothing to respond to, revise **First Message**. If the character quickly loses their distinctive voice, revisit **Personality / Character** or the examples. If the model misses what is happening now, check **Scenario / Setting**. Change one field and repeat the same test to see what helped.

## 5. Bindings & Media — connect the rest of the experience

| Option | When to use it |
| --- | --- |
| **User Persona** | To define who the character is talking to. Mara can know the player as an inspector instead of an unnamed stranger. |
| **System Prompt** | For ongoing narration rules, such as point of view, reply format, and who controls player actions. [System Prompts](#/course-system-prompt). |
| **Lorebooks** | For reusable world facts such as access restrictions at the docks. Create an entry in [Lorebooks](#/course-lorebooks) and select the appropriate book in the card. |
| **Visual Mode** | Choose text, emotion sprites, SoW Live, or VRM. For a graphical mode, select the actual pack or model in the corresponding list and check the result in chat. [Avatar guide](#/avatars). |
| **Voice Synthesis** | Pick a speech option or keep **No Sound**. Options have their own settings. [Test the voice](#/tts) on a short line before using it in a call. |

<figure class="doc-shot"><a href="assets/character_editor_4.png" aria-label="Open full-size screenshot — Bindings and media"><img src="assets/character_editor_4.png" loading="lazy" decoding="async" alt="Bindings and media"></a><figcaption>Bindings and media</figcaption></figure>

## 6. State Variables — add state once the basic chat works

Start with one value, such as an integer `inspections` starting at 0. Choose whether it belongs to the character, player, or shared scene. For numbers you can set bounds. Write the variable’s English prompt template and place `{value}` where its current value belongs. For example: “Completed inspections: {value}. Increase after a full inspection, not when someone merely proposes one.”

Test “Let’s inspect the lift” and “The inspection is complete” as separate actions. Compare the displayed value after each. Hiding a variable from the chat panel affects visibility there. Hiding it from the prompt affects whether the model sees the value. See [State Variables](#/course-custom-variables) for more examples and types.

<figure class="doc-shot"><a href="assets/character_editor_5.png" aria-label="Open full-size screenshot — State variables in the card editor"><img src="assets/character_editor_5.png" loading="lazy" decoding="async" alt="State variables in the card editor"></a><figcaption>State variables in the card editor</figcaption></figure>

## 7. Metadata & Export — import and share a card

**Import.** Use the import action on the editor toolbar and choose a **PNG character card** or **JSON** file. An ordinary PNG may be a picture without character data. After importing, check the name, description, and greeting, then save and open a test chat. If the app offers to import an attached lorebook, review what will be added before confirming.

**Metadata.** Tags, creator information, and card versions help users identify variants and preserve credit. Give your card a clear version if you expect to share updates.

<figure class="doc-shot"><a href="assets/character_editor_6.png" aria-label="Open full-size screenshot — Metadata and export section"><img src="assets/character_editor_6.png" loading="lazy" decoding="async" alt="Metadata and export section"></a><figcaption>Metadata and export section</figcaption></figure>

**Export.** Use **Export JSON** for the card file or **Export PNG** when the editor can embed the card in the chosen image. Review the text and any attached material before sharing it. If portability matters, re-import the exported file in a test profile and check that it contains what you intended. To transfer a whole library or conversations, use a [.sowpack backup](#/backups).

<figure class="doc-shot"><a href="assets/character_editor_7.png" aria-label="Open full-size screenshot — Import and export shortcuts on the editor toolbar"><img src="assets/character_editor_7.png" loading="lazy" decoding="async" alt="Import and export shortcuts on the editor toolbar"></a><figcaption>Import and export shortcuts on the editor toolbar</figcaption></figure>

Once the card replies the way you intended, try a [user persona](#/course-persona) to explore the same story from a different role or use the [reply workshop](#/better-replies) to refine the tone and behavior.
