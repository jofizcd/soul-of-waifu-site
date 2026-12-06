# Lorebooks — teach the character about your world

A lorebook stores facts useful across scenes: where the hangar is, who issues passes, or which places are closed to visitors. When an entry activates, the model receives it as extra context for the reply. That helps it follow the setting. Test the result in chat, because activation does not guarantee that the model will state the fact exactly as written.

Continue the scene with Mara and Ivo. Mara is the [character](#/character-creation); Ivo is the [user persona](#/course-persona). The lorebook adds a rule that matters to both: visitors can enter Dock 7 only with a station crew escort.

## 1. Create your first entry

1. Open **Workshop → Lorebooks** and create a book called **Orbital Station**.
2. Add an entry named **Dock 7**. Make sure it is active.
3. Set **Activation type** to **Keywords**. Enter `Dock 7, Seventh Dock` in the include keys. Leave exclusions and secondary keys empty for your first test.
4. Write this entry content: “Dock 7 is closed to unescorted visitors. Only station crew can escort visitors into the dock.” Leave the injection mode on **Passive** so the entry describes a standing fact. Save the lorebook.

The entry title helps you find it in the editor. Configure the keywords separately. Write each fact so it makes sense on its own. “You need a pass to enter” leaves the model guessing where and who the rule applies to.

<figure class="doc-shot"><a href="assets/lorebooks_editor.png" aria-label="Open full-size screenshot — Lorebook entry and its activation terms"><img src="assets/lorebooks_editor.png" loading="lazy" decoding="async" alt="Lorebook entry and its activation terms"></a><figcaption>Lorebook entry and its activation terms</figcaption></figure>

## 2. Attach the book and test it in chat

Open Mara in [Character Editor](#/character-creation), go to **Bindings & Media → Lorebooks**, select **Orbital Station**, and save the card. Start a fresh conversation so prior turns about the dock cannot influence the test.

1. Ask, “Can I enter Dock 7 alone?” A useful answer explains the escort requirement, even if Mara uses her own words.
2. To check for false positives, open **another fresh chat** and ask about the dining hall without mentioning the dock. In the first chat, the keyword could still be present in recent messages.
3. If the rule never appears, temporarily choose **Always in memory** and repeat the test. If the reply now reflects the rule, inspect the keywords and scan depth. Restore the original activation type afterward.

## 3. Tune the keyword search

| Setting | How to use it |
| --- | --- |
| **Depth / Individual depth** | Controls how many recent messages are scanned. The book depth is the default, with an optional override per entry. An empty override leaves the book setting in effect. Deeper scans can keep finding keywords from an earlier scene. |
| **Include and exclusion keys** | Include keys can activate the entry. An exclusion match can stop it from activating. Start with specific names. The broad term “dock” may bring in Dock 7 rules when discussing an unrelated dock. |
| **Secondary keys and Condition** | Use these when the primary match should not be enough. For example, use “Dock 7” as the primary key and “pass” as a secondary key. With secondary checking enabled, **At least one** needs one match, **All** needs every match, **None** needs no matches, and **Not all** needs at least one key to be absent. |
| **Whole words only / Match case** | Whole-word matching keeps short keys from matching inside unrelated words. Consider plurals and other word forms when enabling it. Match case is useful when capitalization changes what a term means. |
| **Regular expressions** | For more complex variants, enter one pattern per line. Start with plain keywords and only switch when you need patterns. Test a line that should match and a similar line that should not. |
| **Recursion and Passes** | Allows a matched entry to trigger other entries through their keys. For example, the Dock 7 entry mentions the Red Crew, and another entry explains who they are. Verify the direct match first, then test the connection and the number of passes. |

## 4. Choose how facts and events are introduced

- **Keywords** work for a specific place, person, or object. The entry becomes relevant when a configured match appears in recent dialogue.
- **Always in memory** works for a few short facts that apply everywhere, such as a station-wide quarantine. Each always-active entry uses some of the available context.
- **Random** works for an optional event such as a brief comms outage. Use its chance control. If the story must reach a specific event, choose a more predictable condition.
- **Chain** links an entry to a parent. For example, after a power outage, have the emergency crew respond a few turns later. Select the parent, set the delay, and decide whether the chain should repeat.
- **Turn window** restricts an entry to a part of the conversation, such as the opening. Set the first and last turn. A maximum of 0 leaves the window open-ended in the editor.

**Passive** injection supplies a fact about the world. **Active** injection gives the model an event to act on in the current turn. “The dock is closed” is a fact. “An emergency alarm sounds now” is an event. Use Active when you want that kind of change in the scene.

**Sticky** keeps an entry active for additional turns after it fires. **Cooldown** pauses it before it can fire again. **Delay** sets how early in the conversation it can activate. **Chance** controls probability where applicable. **Priority** helps retain the important entry when more matches are available than the context budget can hold. Leave extra restrictions alone for the first test, then introduce one at a time.

## 5. Import, share, and troubleshoot

The editor imports and exports lorebooks as **JSON**. After importing, check the text, activation type, and keys. If an imported character card contains a lorebook, the app may offer to add it to your library. Review its name and check the character’s binding. Use a [.sowpack backup](#/backups) to move the wider library and conversations.

| Symptom | What to check first |
| --- | --- |
| Entry never seems to activate | The book is selected on the card, the entry is active, the message contains the intended key, and no extra condition blocks it. |
| Entry appears in unrelated scenes | Look for a broad key, deep scanning, recursion, or a sticky entry. Retest with one message in a fresh chat. |
| The model knows the fact but breaks the rule | Check for a conflict in the current scene, card, or another book. Write the rule as one clear sentence and run the test again. |
| The event repeats too often | Check chain repetition, chance, and the pause between activations. |

For a first lorebook, one book, one entry, and two test messages are enough. Add other entries when a fact emerges that you expect to reuse.
