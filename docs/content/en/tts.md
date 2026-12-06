# Voice Settings and calls

Three parts work together in a voice conversation. The **dialogue model** writes the reply. **Text-to-speech (TTS)** reads it in the character’s voice. **Speech recognition (STT)** helps the app understand what you say into the microphone. Check them in that order: get a text reply, play a voice sample, then test a call. That way a failure points to a specific step.

## 1. Open a character’s Voice Settings

In **Main Hub**, use the speaker button on the character card. Voice settings are saved for that character. For text-only chat, keep **No Sound**. Pick a short test line in the language you normally use with the character.

<figure class="doc-shot"><a href="assets/main_hub_character_card_voice_button.png" aria-label="Open full-size screenshot — Voice settings shortcut on the character card"><img src="assets/main_hub_character_card_voice_button.png" loading="lazy" decoding="async" alt="Voice settings shortcut on the character card"></a><figcaption>Voice settings shortcut on the character card</figcaption></figure>

<figure class="doc-shot"><a href="assets/text_to_speech_menu.png" aria-label="Open full-size screenshot — Character voice settings"><img src="assets/text_to_speech_menu.png" loading="lazy" decoding="async" alt="Character voice settings"></a><figcaption>Character voice settings</figcaption></figure>

## 2. Pick a speech engine and a voice

| Option | What to check |
| --- | --- |
| **Edge-TTS** | This option uses a network connection. Choose a voice and play the test sample while online. |
| **Supertonic, Kokoro, Piper** | These run locally once their files are ready. Download the matching pack from **Models** in the voice window. Check the chosen voice’s language, since coverage varies by engine and pack. If Piper reports that it needs eSpeak NG data, follow the in-app prompt. |
| **Custom API** | Enter the speech service’s Base URL, key if required, and exact model and voice identifiers. Response format, speed, and style instructions depend on what the service supports. Start with a short sample and a supported format. This is separate from the dialogue provider. |
| **AllTalk Server** | Connects to a separately running server. Check the server address, whether it is reachable, and the exact voice name. Select a language if the configuration offers one. |

<figure class="doc-shot"><a href="assets/text_to_speech_menu_3.png" aria-label="Open full-size screenshot — Local voice model availability"><img src="assets/text_to_speech_menu_3.png" loading="lazy" decoding="async" alt="Local voice model availability"></a><figcaption>Local voice model availability</figcaption></figure>

After choosing an engine, select a voice. If language or speed controls are available, begin at normal speed and listen to two samples: a short sentence and one containing the character’s name. Change one option, listen again, then **Save** the result.

<figure class="doc-shot"><a href="assets/text_to_speech_menu_2.png" aria-label="Open full-size screenshot — Voice configuration and the test button"><img src="assets/text_to_speech_menu_2.png" loading="lazy" decoding="async" alt="Voice configuration and the test button"></a><figcaption>Voice configuration and the test button</figcaption></figure>

## 3. Speak one line in chat

Open the same character’s chat and choose the voice action on an existing reply. If there is a synthesis indicator, wait for the audio. If the preview works but the line does not play, check that the settings were saved for this character and that chat audio is not muted. If there is no new text reply either, first check the [dialogue model](#/llm-setup).

<figure class="doc-shot"><a href="assets/chat_page_generating_voice.png" aria-label="Open full-size screenshot — The chat while a voice line is being synthesized"><img src="assets/chat_page_generating_voice.png" loading="lazy" decoding="async" alt="The chat while a voice line is being synthesized"></a><figcaption>The chat while a voice line is being synthesized</figcaption></figure>

## 4. Check your microphone and start a call

1. In **Settings → System & Audio**, check your microphone and playback device. Do this again if you just plugged in a headset, since the system default may have switched. Check operating-system microphone permissions if there is no input.
2. If the selected mode uses local speech recognition, open **Speech recognition** in the voice window and prepare one suitable model. Recognition is for your microphone input. It does not change the character’s voice.
3. Use the call button on the character card. If the communication picker appears, choose **Soul of Waifu System** for the dedicated conversation window. [Soul Companion](#/course-soul-companion) is the mode for interacting with the character on your desktop.
4. Say one short sentence and wait to hear a reply. To test interruption, get one normal exchange working first, then speak during the next reply and check how the chosen mode responds.

<figure class="doc-shot"><a href="assets/system_and_audio_settings.png" aria-label="Open full-size screenshot — System and Audio settings"><img src="assets/system_and_audio_settings.png" loading="lazy" decoding="async" alt="System and Audio settings"></a><figcaption>System and Audio settings</figcaption></figure>

<figure class="doc-shot"><a href="assets/system_and_audio_settings_2.png" aria-label="Open full-size screenshot — More device and audio options"><img src="assets/system_and_audio_settings_2.png" loading="lazy" decoding="async" alt="More device and audio options"></a><figcaption>More device and audio options</figcaption></figure>

<figure class="doc-shot"><a href="assets/main_hub_character_card_call_button.png" aria-label="Open full-size screenshot — Call shortcut on a character card"><img src="assets/main_hub_character_card_call_button.png" loading="lazy" decoding="async" alt="Call shortcut on a character card"></a><figcaption>Call shortcut on a character card</figcaption></figure>

## If you cannot hear something

| What you see | Check first |
| --- | --- |
| The voice preview is silent | Speech engine, the local pack or network connection, volume, and playback device. |
| The preview works, but chat is silent | The saved voice on this particular card, mute state, and whether synthesis is still in progress. |
| You can hear the character but they cannot hear you | Microphone selection, muted input, system permission, and speech recognition readiness. |
| The call opens with no new text or audio | Try a regular text chat. If there is no reply there, check the dialogue model before changing audio options. |
| The voice mispronounces names or words | Check the selected language using a short sample. Then compare a voice or engine that supports that language. |

For more about the dedicated conversation view, see [Soul of Waifu System](#/course-sow-system).
