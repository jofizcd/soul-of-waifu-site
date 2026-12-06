# Introduction

Soul of Waifu 3.0.0 is a desktop app for conversations and roleplay with AI characters. Start with a text chat, give a character a voice, bring several characters into a room, or play a campaign with an AI Game Master. For your first session, you only need one character and one working model.

## What makes a conversation work

**The character** is who you talk to. Their card can contain a name, personality, backstory, opening line, and dialogue examples. You can start with an existing card or make one in the [Character Editor](#/character-creation). **The language model** generates new replies. The same card can sound a little different with a different model. **The chat** is where one conversation unfolds: what you said, how the character replied, and where you left off.

Imagine a scene on a space station. Mara’s card describes her as a cautious mechanic who double-checks every alarm. You write, “Dock 7 just went dark. Should we go take a look?” The model uses the card and the scene to write her response. If you later decide to play an inspector, that is your role in the conversation. You can describe it in a [user persona](#/course-persona).

## What you see when you first open the app

**Main Hub** is where you can open a character and start a conversation. If you have an empty library, it will look something like this:

<figure class="doc-shot"><a href="assets/main_page_empty.png" aria-label="Open full-size screenshot — Main Hub before any characters are added"><img src="assets/main_page_empty.png" loading="lazy" decoding="async" alt="Main Hub before any characters are added"></a><figcaption>Main Hub before any characters are added</figcaption></figure>

The setup wizard may offer a starter character. If you skipped that step, you can get a card from [Soul Hub](#/workshop-library), import one, or create your own. To check that you are ready, open a chat and send a short message. The greeting may already be visible because it comes from the card. The sign of a working connection is **a new reply after your message**.

## Where the model runs

Choose one of these routes for your first conversation:

- **On your computer.** Models Hub lets you choose and download a local model. It needs storage and memory, and reply speed depends on your hardware. Once downloaded, the model needs to be loaded before it can reply.
- **Through a cloud provider.** Connect a supported service in API & Providers. The service processes the requests you send to it. Model availability, limits, and possible charges depend on the service and your account.

Both routes lead to the same first action: open a character and send a message. The [models and providers guide](#/llm-setup) explains the choices and walks you through setup.

## Where to go after the first reply

| If you want to… | Open |
| --- | --- |
| Create a character or define how a world works | [Character Editor](#/character-creation), [Lorebooks](#/course-lorebooks), and [System Prompts](#/course-system-prompt) |
| Hear a character speak or give them an avatar | [Voice settings and calls](#/tts) and [SoW Live Studio / VRM](#/avatars) |
| Revisit an event or try a different path in the story | [Soul Memory](#/course-soul-memory) and [chat branches](#/chat-and-voice) |
| Bring several characters into one conversation | [Soul Lounge](#/soul-lounge) |
| Play a ready-made adventure with an AI Game Master | [Soul Stage](#/course-soul-stage) |
| Keep a character on your desktop alongside other apps | [Soul Companion](#/course-soul-companion) |

## Pick your first step

**New to the app?** Start with [Installation](#/installation), then follow [Quick Start](#/quick-start) until you get your first reply.

**Coming from 2.5.1?** Start with [Backups and migration](#/backups). Prepare your `.sowpack` before setting up the new version, then check a familiar character and conversation after restoring it.

**Want to understand AI first?** Read [Language models from scratch](#/course-llm). If your model already replies and you want to shape the conversation, try [Get the reply you want](#/better-replies).
