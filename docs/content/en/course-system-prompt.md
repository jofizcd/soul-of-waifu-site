# System Prompts — set rules for the narrator

A system prompt gives the model standing instructions about who narrates, how much to describe, and who controls each role. You can reuse a preset across characters. Start with one rule whose effect you can recognize in a reply.

Continue the scene with Mara and Ivo. Mara is the station mechanic; Ivo is the inspector played by the user. We want Mara to respond to Ivo’s suggestion about opening a damaged lift while leaving the player free to decide what Ivo does next.

## 1. Put each instruction in the right place

| What you want to specify | Where it belongs |
| --- | --- |
| Mara is cautious and speaks in short sentences | The [character card](#/character-creation). This describes her across scenes. |
| The player is Ivo, a visiting inspector | The [user persona](#/course-persona). |
| Entering Dock 7 requires an escort | A [lorebook](#/course-lorebooks). This is a reusable setting fact. |
| Describe Mara’s actions and leave Ivo’s decisions to the player | The system prompt. This is a narration rule. |
| The lift stays broken in this scene until someone finds the diagram | [Author’s Notes](#/chat-and-voice). Change the note when the scene moves on. |

Keeping these roles distinct makes rules easier to reuse. If the same subject appears in several places, check that the instructions agree.

## 2. Create and save a preset

1. Open **Workshop → System Prompts**.
2. Choose **New** to start a preset. If you have a useful existing preset, choose **Duplicate** and edit the copy. Give it a name you will recognize later, such as **Roleplay — player controls their actions**.
3. Enter the example below under **System prompt instructions**. Keep the standard context order for the first test.
4. Choose **Save preset**. Save future edits before testing the preset again in chat.

> Narrate as {{char}}. Describe one action by the character and give their spoken response. Leave {{user}}’s actions, thoughts, and decisions to the player. When the scene reaches a choice, give the player space to respond.

`{{char}}` inserts the character name, and `{{user}}` inserts the active persona’s name. The editor offers buttons for supported macros. Check which persona is active before testing. The token counter helps you keep an eye on instruction length. Add rules when you can identify the part of the reply they should change.

<figure class="doc-shot"><a href="assets/system_prompt_editor.png" aria-label="Open full-size screenshot — System prompt editor"><img src="assets/system_prompt_editor.png" loading="lazy" decoding="async" alt="System prompt editor"></a><figcaption>System prompt editor</figcaption></figure>

## 3. Apply the preset to the right scope

- **One conversation.** Open the chat menu, choose **Switch system prompt**, and select the saved preset. Check the confirmation. This is useful for comparing two presets in the same kind of scene.
- **One character card.** In [Character Editor](#/character-creation), choose the preset under **Bindings & Media → System Prompt** and save the card. Open a test chat and check the active selection.
- **New and imported characters.** Use **Set as default** in the preset editor if you want to use that preset as their starting point. Use the same control to clear the default. Check the selection in any conversation already in progress.

## 4. Test one rule in the same scene twice

Open a fresh chat with Mara and write as Ivo: “I show you my pass. Can we open the lift now?” Keep one baseline response. Then apply the new preset and use the same request in a second fresh conversation.

Look for three things: **Mara replies as herself**, **she leaves Ivo’s decision to the player**, and **the player has something to respond to**. If the model still invents an action for Ivo, remove vague instructions such as “keep the story moving at any cost” and retry. Compare several replies because generation varies from one attempt to another.

| What you want | An instruction you can test |
| --- | --- |
| Shorter replies | “Describe one observable action, then give one short spoken line.” |
| Room for disagreement | “If {{char}} has a reason to disagree, let them explain it and give the player a chance to respond.” |
| Player control of their actions | “Do not continue {{user}}’s actions beyond their latest message. Stop at the point where they need to decide.” |

## 5. Decide when to change context order

The **Context assembly order** list controls the sequence of available blocks. Start with the default. Before reordering anything, check that the right card and persona are selected, the lorebook entry activates, and an Author’s Note is not giving a conflicting direction.

| Block | What it contributes |
| --- | --- |
| **System prompt** | Standing narration rules and reply format. |
| **Character info / Persona info** | Who replies and who they are talking to. |
| **Lorebook** | Activated facts and rules of the setting. |
| **Story summary** | Condensed past events, when available. |
| **Author’s Notes** | Guidance for the current conversation or scene. |

To compare different orderings, duplicate the preset, move one block, and repeat the same test. **Reset** returns the block order to its standard setting. Choose your saved preset to recover its prior instruction text. Changing order alone cannot guarantee that a model follows an instruction.

## If a rule is ignored

1. Confirm that the preset was saved and selected in this chat.
2. Remove conflicting instructions from the card, preset, and Author’s Notes. For example, “continue both characters’ actions” conflicts with “leave actions to the player.”
3. Retest in a fresh conversation so prior messages do not provide examples of the opposite behavior.
4. If a short, clear rule still works inconsistently, compare another model using the same preset and opening. Continue with the [reply workshop](#/better-replies) for a complete comparison.
