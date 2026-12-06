# Discord Gateway course

Discord Gateway connects a Soul of Waifu character to your Discord bot. You decide who can talk to it and which character appears in each channel. Start with a private test server and one text channel.

## Prepare the bot

In the [Discord Developer Portal](https://discord.com/developers/applications), create an application and open its Bot page. Copy the token into Discord Gateway and enable Message Content Intent so the bot can read ordinary messages it has access to. Invite it to your test server and give it access to the channel and permission to send messages. If you are testing history, check the permission to read message history as well.

Treat the token as a password. If it appears in a screenshot, log, or message, reset it in the Developer Portal and update it in Soul of Waifu. The old token will stop working after the reset.

<figure class="doc-shot"><a href="assets/discord_gateway_settings_1.png" aria-label="Open full-size screenshot — Discord Gateway settings"><img src="assets/discord_gateway_settings_1.png" loading="lazy" decoding="async" alt="Discord Gateway settings"></a><figcaption>Discord Gateway settings</figcaption></figure>

On the bot settings screen, start with the token and default character. The default is used for permitted conversations without a separate character binding.

## Restrict access and assign characters

In Settings & Security, fill in the allowed users, servers, and channels. An empty list leaves that category unrestricted. Select entries or enter comma-separated IDs. Allow only your own account and test channel for the first check. For a shared channel, set a per-user cooldown to prevent repeated messages from creating unnecessary model requests.

Under Channel Character Bindings, select the channel, pick a character, and choose Bind Channel. The binding determines who answers in the channel. Channel access is configured separately. Choose Save Settings, then Start Bot. Enable Auto-start Bot after manual startup works.

<figure class="doc-shot"><a href="assets/discord_gateway_settings_2.png" aria-label="Open full-size screenshot — More bot and connection settings"><img src="assets/discord_gateway_settings_2.png" loading="lazy" decoding="async" alt="More bot and connection settings"></a><figcaption>More bot and connection settings</figcaption></figure>

Use this screen to review access rules and bindings before startup. If different characters answer in different channels, check each channel ID against the selected card.

## Test a conversation

<figure class="doc-shot"><a href="assets/discord_gateway_bot_ready.png" aria-label="Open full-size screenshot — Bot ready status"><img src="assets/discord_gateway_bot_ready.png" loading="lazy" decoding="async" alt="Bot ready status"></a><figcaption>Bot ready status</figcaption></figure>

Bot Active indicates that the bot connected. Now send a short test message from an allowed channel and wait for the selected character to reply.

<figure class="doc-shot"><a href="assets/discord_gateway_chat.png" aria-label="Open full-size screenshot — A successful exchange in Discord"><img src="assets/discord_gateway_chat.png" loading="lazy" decoding="async" alt="A successful exchange in Discord"></a><figcaption>A successful exchange in Discord</figcaption></figure>

A working conversation shows both sides of the exchange. Check the character name and confirm the reply appeared in the correct channel. In Servers & Dialogs, select a server, channel, or contact, refresh the list, read the history, and send a message to the selected conversation.

For Connection Error, check the token and connection to Discord. If the bot is active but silent, check Message Content Intent, channel permissions, allowlists, and the cooldown. Then message the same character inside Soul of Waifu to see whether the model generates replies. Choose Stop Bot when you finish. Discord Rich Presence controls your profile activity status and is configured separately.
