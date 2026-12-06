# Backup & Migration

Use this guide to bring your library from 2.5.1, make a backup in Soul of Waifu 3.0.0, or recover from choosing the wrong archive. The main backup format is **.sowpack**. A package can contain character cards, conversations, settings, and optional assets. Before restoring, check **whose backup it is, when it was made, and what it includes**.

## Choose your situation

| What you want to do | Where to start |
| --- | --- |
| Move from **2.5.1** to a new **3.0.0** installation | Export in the older app and choose restore in the first-launch wizard. |
| Protect your data before updating or reinstalling | Create a fresh package in Settings and save it outside the installation folder. |
| Restore data in an existing 3.0.0 installation | Export the current state first, then open the restore section and check the package contents. |
| Undo a restore that used the wrong package | Look for the safety snapshot created **before** the restore. |

## Move from 2.5.1 to 3.0.0

1. **Open 2.5.1.** Export a `.sowpack` from its backup section. Wait for the export to finish, find the file, and move or copy it to a separate folder. Keep the old installation available until you have checked the result.
2. **Open 3.0.0.** In the [First Launch wizard](#/quick-start), choose to restore a backup and select the file you prepared. If setup is already complete, use the restore controls described below.
3. **Wait for the restore to finish and restart the app** when prompted. If automatic relaunch fails, close and reopen the app manually before editing restored data.
4. **Verify the result.** Open a familiar card, then a conversation with a recognizable last message. If you brought over campaign material, memories, or avatars, check them in the appropriate mode. Keep your original 2.5.1 archive until everything important has been checked.

If you still have an old shortcut, verify the version of the app you just opened. If conversations are back but new replies fail, check the [dialogue model or provider](#/llm-setup). A successful restore and a working model connection are separate checks.

## Create a backup in 3.0.0

Open **Settings → Backup & Migration**.

1. In the export section, select the groups you want to include. **Characters & Chats** is mandatory. **Defaults** restores the recommended selection. **Select All** can include API credentials, so check that group afterward. **Clear** deselects optional groups.
2. Use **Recalculate** if you recently added or removed a large amount of material and want a fresh size estimate. Check free space at the destination. Chat images, visual assets, and local voice files can increase the package size considerably.
3. Use **Browse** to choose where to save it. Give the backup a recognizable filename, such as `sow-before-update.sowpack`. Create the package and wait for confirmation.
4. Confirm the file is in the chosen folder. Keep important backups outside the app installation, for example on a separate drive. Restrict access to archives containing credentials or personal conversations.

<figure class="doc-shot"><a href="assets/backup_settings.png" aria-label="Open full-size screenshot — Backup and Migration with the available data groups"><img src="assets/backup_settings.png" loading="lazy" decoding="async" alt="Backup and Migration with the available data groups"></a><figcaption>Backup and Migration with the available data groups</figcaption></figure>

### Decide what to include

| Group | When to include it |
| --- | --- |
| **Characters & Chats** | Mandatory. Includes character cards, chat branches, system prompts, personas, and attached lorebooks. |
| **Configuration and interface** | Include to bring back interface preferences, hotkeys, voice settings, and local presets. |
| **API keys and endpoints** | Enable only when moving credentials to a trusted installation. This group is off by default. Keep it off in any copy you intend to share, and review the other groups for private content. You can reconnect providers manually later. |
| **Soul Memory**, **Soul Stage**, and **Soul Lounge** | Choose the modes whose data you want to retain: character memory, scenes and campaign state, or group rooms and their history. |
| **Avatar cache and previews** | Include if you need local card thumbnails, icons, and cached previews. |
| **Backgrounds and ambient audio** and **Chat media** | Include to keep custom backgrounds, ambient tracks, generated images, and message attachments. Review the size estimate. |
| **Character visualization assets** | Includes visualization used by characters, such as SoW Live models, VRM avatars, and emotion images. |
| **SoW Live Studio projects** | Include to continue editing projects with layers, expressions, and movements. If you also need a ready-to-use character avatar, review the visualization-assets group. |
| **RP AI Studio drafts and versions** | Include to retain unfinished work and version history. |
| **Text-to-speech and speech recognition (STT) files** | Include to carry local voice resources and recognition models over instead of downloading them again. These groups can take significant space. |

**Local language-model GGUF files are outside the package.** Open the model folder from Settings or **Models Hub → My Models**, copy the relevant files separately, and select their folder on the new computer. Refresh the list, load the model, and send a test message. [Models Hub guide](#/llm-setup).

## Restore a package into an existing installation

1. If this installation already contains anything you want to keep, export a separate backup of its current state. **Restoring can replace existing data.** To bring in just one character, use card import through [Character Editor](#/character-creation).
2. In Restore, choose the package. Check its export date, app version, character count, and contents. Use **Change file** if the details do not match what you intended to restore. If the app warns that the package is newer, use a matching version where possible: an older app may ignore some newer options.
3. Start the restore and read the confirmation before proceeding. The app creates a safety snapshot before overwriting files. Wait for completion and choose **Restart now**. Until you restart, the app may still be using old data in memory, and a new save can overwrite the restored files.
4. After restarting, verify characters, conversations, and the optional groups you included. Reconnect any provider credentials you excluded and load any GGUF you moved separately.

<figure class="doc-shot"><a href="assets/backup_settings_2.png" aria-label="Open full-size screenshot — Export and restore controls"><img src="assets/backup_settings_2.png" loading="lazy" decoding="async" alt="Export and restore controls"></a><figcaption>Export and restore controls</figcaption></figure>

## Use a safety snapshot to roll back

A snapshot records the installation state **before** a restore. In the same settings tab, open the safety snapshots list, refresh it if needed, and find the entry by date and time. Choose **Rollback** after confirming it is the right entry. The files return to the state recorded at that time. If you have created any new conversations or other important data since then, export your current state separately before rolling back.

Snapshots are local to the installation. Keep a separate `.sowpack` for moving between computers or recovering after disk loss.

## If the result is different from what you expected

- **The archive will not open.** Check that it is the exported backup package, not a character card or an unrelated archive. Export a fresh copy from the original installation if possible.
- **Part of the library is missing.** Check the package date and contents and make sure you restarted. To recover a group that was left out, return to the source installation and export it with that group included.
- **Data is back but the character does not reply.** Check local model readiness or provider setup. A GGUF is not included, and credentials may be absent if you excluded them.
- **You selected the wrong archive.** Stop making changes to the library. Find the snapshot created before the restore or use your own fresh backup. If you are unsure which file to use, contact [support](#/support) with the app version and exact error. Keep your private package and credentials out of the report.
