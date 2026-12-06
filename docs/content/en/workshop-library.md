# RP AI Studio / Soul Hub

**RP AI Studio** turns your idea into a draft character, lorebook, or scene. **Soul Hub** lets you start with something from a catalogue. Both routes end with an item you can find in the app, open in the relevant editor or mode, and test before using it in a long session.

If you have an idea for Mara and Ivo’s story, start in Studio. If you want to play today and have not decided whom to meet, start with Soul Hub.

## 1. RP AI Studio — choose what to create

Open **Workshop → RP AI Studio** and pick a document type:

| Type | What to prepare | Where to test it |
| --- | --- | --- |
| **Character** | Who they are, what they want, how they speak, and how they meet the player. | [Character Editor](#/character-creation) and a fresh chat. |
| **Lorebook** | The setting and reusable facts you want to appear across scenes. | [Lorebooks](#/course-lorebooks), then a chat with the book attached. |
| **Soul Stage scene** | A place, an opening problem, and a first decision for the player. | [Soul Stage Editor](#/stage-editor), then the first turn of a campaign. |

Before generating, check **LLM Provider** in Studio. A local model needs to be loaded; a cloud provider needs a working connection and available model. When in doubt, test a short message in an ordinary chat using the same model first. [Models and providers](#/llm-setup).

<figure class="doc-shot"><a href="assets/rp_ai_studio.png" aria-label="Open full-size screenshot — Choose a project type"><img src="assets/rp_ai_studio.png" loading="lazy" decoding="async" alt="Choose a project type"></a><figcaption>Choose a project type</figcaption></figure>

## 2. Write the Brief

Give the model a starting point in the concept field. For a character, try:

> Mara maintains cargo lifts on an orbital station. She speaks tersely and will not open a damaged lift before inspecting it. Inspector Ivo arrives ten minutes before a scheduled check. In the greeting, have Mara ask him for the wiring diagram and leave his response to the player.

Use genre, role, motive, world, backstory, relationship, and first meeting to make the brief more specific where the chosen type shows those fields. Leave room for the model to invent details you are happy to delegate. Tone helps set the style, and detail level affects the amount of material. Choose additional options according to your goal:

- **Character:** request alternate greetings or state variables when you know what you will use them for. One greeting is enough for a quick test. If you request an avatar prompt, review that text separately from the card.
- **Lorebook:** use categories and entry count to set the scope. For example, ask for three entries covering dock access, the emergency crew, and the closed lift. Ask for usable facts that can carry over into other conversations.
- **Scene:** set difficulty, solo mode, quests, or danger clocks if those are part of the experience you want to test. The first playable version needs a clear place, an objective, and one opening decision.

<figure class="doc-shot"><a href="assets/rp_ai_studio_brief.png" aria-label="Open full-size screenshot — The brief before generation"><img src="assets/rp_ai_studio_brief.png" loading="lazy" decoding="async" alt="The brief before generation"></a><figcaption>The brief before generation</figcaption></figure>

## 3. Generate, review, and save the Draft

Choose **Generate** and wait for the draft. If generation does not begin, check that the concept is filled in and that the selected model works. Read the result as someone who has never seen the brief:

- In a **character card**, names and roles should agree, and the greeting should give the player something to respond to.
- In a **lorebook**, check facts and activation keys. “Dock 7” is a better key for a specific access rule than “door.”
- In a **scene**, compare the opening to the starting state. If the opening asks the player to show a pass, check that the player knows who has it and how it can be used.

Edit the fields that matter before saving. If you lose a useful draft during revision, look in version history. Check the version’s contents before restoring it.

<figure class="doc-shot"><a href="assets/rp_ai_studio_draft.png" aria-label="Open full-size screenshot — A generated draft for review"><img src="assets/rp_ai_studio_draft.png" loading="lazy" decoding="async" alt="A generated draft for review"></a><figcaption>A generated draft for review</figcaption></figure>

Select **Save to Library** and wait for confirmation. Find the saved character, lorebook, or scene in its matching editor. **Open in Editor** saves the item first and then opens the appropriate editor. **Export** creates a separate JSON file on disk for sharing or moving an individual item. To move a whole library or conversations, use a [backup](#/backups).

<figure class="doc-shot"><a href="assets/rp_ai_studio_2.png" aria-label="Open full-size screenshot — Save to Library in the studio toolbar"><img src="assets/rp_ai_studio_2.png" loading="lazy" decoding="async" alt="Save to Library in the studio toolbar"></a><figcaption>Save to Library in the studio toolbar</figcaption></figure>

## 4. Soul Hub — bring in something ready-made

Open **Soul Hub** and select a source or category for the kind of material you want. A character card gives you someone to talk to. A lorebook adds setting details. A scenario gives you an adventure to play in Soul Stage. Read the description and author information where available. Start with one item so you know what to look for after downloading it.

<figure class="doc-shot"><a href="assets/soul_hub.jpg" aria-label="Open full-size screenshot — The Soul Hub catalogue"><img src="assets/soul_hub.jpg" loading="lazy" decoding="async" alt="The Soul Hub catalogue"></a><figcaption>The Soul Hub catalogue</figcaption></figure>

Use the item’s download action and wait for the result. Then check it in the right place:

1. **Character:** find the card in Main Hub or Character Editor and open a fresh chat.
2. **Lorebook:** open Lorebooks, review an entry, and attach the book to a card if you want to use it in chat.
3. **Scenario:** find it in the Soul Stage lobby, read the opening, and take one turn.

<figure class="doc-shot"><a href="assets/soul_hub_2.png" aria-label="Open full-size screenshot — A list of entries available through Soul Hub"><img src="assets/soul_hub_2.png" loading="lazy" decoding="async" alt="A list of entries available through Soul Hub"></a><figcaption>A list of entries available through Soul Hub</figcaption></figure>

If the item is visible but the character gives no new reply, check the dialogue model. If the item never appears, check the result message and the relevant library or mode first. Review the creator’s terms before reposting or adapting someone else’s work. A catalogue listing alone does not grant redistribution rights.
