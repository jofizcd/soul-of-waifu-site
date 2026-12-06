# SoW Live Studio / VRM — live avatars

Use **SoW Live Studio** to make a live 2D avatar from artwork. If you already have a compatible **VRM** 3D model, you can connect it directly to the character. Start with the asset you have. One movement and one expression are enough for a first test.

| What you have | Where to start |
| --- | --- |
| A character drawing as PNG or PSD | Open **Workshop → SoW Live Studio** and import the artwork. |
| A `.sowlive` project or model | Open it in Studio to inspect or edit it, or select a finished model in the character’s visualization settings. |
| A ready-made `.vrm` model | Go to the VRM connection steps below. |
| A portrait for the character card | Add it as the [card avatar](#/character-creation). You can make a live avatar later. |

## 1. Import artwork into SoW Live Studio

At the opening screen, choose a PNG, PSD, or `.sowlive` file. Use artwork you are allowed to edit and display. If the PSD already has separate layers, check that the parts you expect are visible after import. A flat PNG needs preparation before independent parts can move. You can separate parts manually or use Studio’s markup and cutout tools. Importing the portrait is the starting point.

<figure class="doc-shot"><a href="assets/sow_live_studio_empty.png" aria-label="Open full-size screenshot — The Studio import screen"><img src="assets/sow_live_studio_empty.png" loading="lazy" decoding="async" alt="The Studio import screen"></a><figcaption>The Studio import screen</figcaption></figure>

### Start with the face or one small movement

In **Layers**, keep the base illustration and choose one part to animate. For a blink, check open and closed eye states. For hair motion, begin with a single lock of hair. Assign the appropriate layer role and check visibility and layer order. If a moving part appears doubled, look for a stationary copy of the same detail in the base.

Open **Rig** and check where the part sits in the neutral pose. Try both ends of the movement: open and closed eyes, or the original and slightly shifted hair positions. If you see a gap or an empty part of the drawing, review the layer edges and overlap. On a first avatar, fix one part before working on full-body movement.

<figure class="doc-shot"><a href="assets/sow_live_studio_rigging.png" aria-label="Open full-size screenshot — Face rigging in SoW Live Studio"><img src="assets/sow_live_studio_rigging.png" loading="lazy" decoding="async" alt="Face rigging in SoW Live Studio"></a><figcaption>Face rigging in SoW Live Studio</figcaption></figure>

<figure class="doc-shot"><a href="assets/sow_live_studio_rigging_2.png" aria-label="Open full-size screenshot — The avatar in the editor"><img src="assets/sow_live_studio_rigging_2.png" loading="lazy" decoding="async" alt="The avatar in the editor"></a><figcaption>The avatar in the editor</figcaption></figure>

## 2. Test an expression, movement, and physics in Preview

In **Emotions**, choose one expression and compare it with neutral. Try a neutral face and a smile. In **Motions**, test one movement. In **Physics**, test one configured part at a time, such as a lock of hair or a moving accessory.

Open **Preview**. Look at the full model, then examine the face at a larger size. Run three checks:

1. At rest, the parts line up and stay steady.
2. During movement, there is no visible break or jump.
3. After trying an expression, the eyes and mouth return to the expected neutral state.

If a problem only becomes clear when zoomed in, adjust that individual part. If your latest movement works in Studio but is missing in chat, check whether you saved or exported the model again after the edit.

<figure class="doc-shot"><a href="assets/sow_live_studio_preview_tab.png" aria-label="Open full-size screenshot — Preview tab"><img src="assets/sow_live_studio_preview_tab.png" loading="lazy" decoding="async" alt="Preview tab"></a><figcaption>Preview tab</figcaption></figure>

## 3. Keep the editable project and prepare the avatar

| Action | Use it when you want to |
| --- | --- |
| **Save the project** | Return to your layers, rig, and settings later. |
| **Export → Save to library** | Prepare a model and find it in the avatar library. If export shows a validation warning, fix the reported issue and retry. |
| **Export .sowlive** | Get a separate file for transferring or sharing the prepared model. |
| **Library** | Find saved avatars and check which model you are about to connect. |

To move editable projects using a backup, check the **SoW Live Studio projects** group. If you also need prepared avatars attached to cards, check **Character visualization assets**. [Backup & Migration](#/backups).

<figure class="doc-shot"><a href="assets/sow_live_studio_library_tab.png" aria-label="Open full-size screenshot — Avatar library"><img src="assets/sow_live_studio_library_tab.png" loading="lazy" decoding="async" alt="Avatar library"></a><figcaption>Avatar library</figcaption></figure>

## 4. Connect SoW Live or VRM to a character

Open the character in Main Hub and use the **Emotions and expressions** shortcut to reach visualization settings. You can also use [Character Editor](#/character-creation) → **Bindings & Media → Visual Mode**.

<figure class="doc-shot"><a href="assets/main_hub_character_card_emotions_button.png" aria-label="Open full-size screenshot — Emotions and expressions shortcut"><img src="assets/main_hub_character_card_emotions_button.png" loading="lazy" decoding="async" alt="Emotions and expressions shortcut"></a><figcaption>Emotions and expressions shortcut</figcaption></figure>

- **For 2D:** choose **SoW Live Model**, select the file or model from the list, confirm its name, and save.
- **For a ready-made 3D avatar:** choose **3D VRM Avatar**, then select the `.vrm` file. If it is not listed, check the VRM folder indicated by the app and refresh the list. This route does not require opening the VRM as an illustration project in Studio.

<figure class="doc-shot"><a href="assets/character_visualization_menu.png" aria-label="Open full-size screenshot — Character visualization settings"><img src="assets/character_visualization_menu.png" loading="lazy" decoding="async" alt="Character visualization settings"></a><figcaption>Character visualization settings</figcaption></figure>

Open a chat and check the framing at the window size you normally use. For VRM, use the left mouse button to move, the wheel to zoom, the right button to rotate, and double-click to reset. For SoW Live, drag to move, use the wheel to zoom, and double-click to reset. If the avatar covers conversation text, start by adjusting its position and scale before editing the project.

<figure class="doc-shot"><a href="assets/chat_page_vrm_model.jpg" aria-label="Open full-size screenshot — VRM avatar displayed in chat"><img src="assets/chat_page_vrm_model.jpg" loading="lazy" decoding="async" alt="VRM avatar displayed in chat"></a><figcaption>VRM avatar displayed in chat</figcaption></figure>

## If the avatar is missing or looks different in chat

| What you see | Check first |
| --- | --- |
| Chat only shows text | Check **Visual Mode** and that a specific model is selected on the card. |
| The model is missing from the list | Verify the format and the folder, then refresh. For a Studio project, check that a model was exported or saved to the library. |
| Preview works but chat shows older changes | Check the selected model name and whether you saved the new version. Select the intended file again if necessary. |
| Movement or blinking reveals a gap | Review the relevant layer’s edges, overlap, and extreme states. Fix one movement at a time. |
| The avatar loads but the character does not speak | Test [voice and speech settings](#/tts) separately. New replies also need a working dialogue model. |
