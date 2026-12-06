# Installation

This guide helps you choose a Soul of Waifu 3.0.0 build, install or open the app, and verify that it starts. To set up a dialogue model and meet your first character, continue with [Quick Start](#/quick-start).

## Before you install

If you already use **2.5.1**, open the old app and export a `.sowpack` backup. Keep it outside the old installation folder. On the first launch of 3.0.0, the setup wizard offers to restore a backup. Keep your original archive and old installation until you have checked your characters and conversations in the new version. [Migration guide](#/backups).

Start with **8 GB of RAM**. For larger local models, **16 GB or more** is recommended. Model downloads are separate from the installer. Check the size of the selected variant in Models Hub and make sure you have enough disk space. If you choose a cloud model, you can have your first conversation without downloading a local model. [Models and providers](#/llm-setup).

## Download the right file

Open the [official release on GitHub](https://github.com/jofizcd/Soul-of-Waifu/releases/latest). For this guide, check that the release title shows **3.0.0** or later. Look for the **Assets** list below the release notes.

| System | File to pick |
| --- | --- |
| Windows 10 / 11 | The installer ending in `-setup.exe`. |
| Linux | `.AppImage` to launch the app from a file, or `.deb` if your system supports DEB packages. |
| macOS 12+ | The `.dmg` disk image. If builds are listed by processor, choose the one for your Mac. |

**Source code (zip)** and **Source code (tar.gz)** are source archives. Use a package from the table to install the app. If multiple builds are listed for your operating system, compare their names and architecture with your computer’s About screen. If **Assets** has no matching build, check the release notes or ask [support](#/support) about availability.

## Windows

1. Open Downloads and run the `-setup.exe` you downloaded.
2. Follow the installer prompts. If you choose a different installation location, make a note of it.
3. Open **Soul of Waifu** from the Start menu. If you are updating and still have an old shortcut, verify the version shown in the app after launch.

If Windows blocks the launch, check where you downloaded the file and read the exact warning. If the download was incomplete, get it again from **Assets**. If the system reports malware, stop and contact [support](#/support) with the filename and exact message.

## Linux

### AppImage

1. Save the `.AppImage` in the folder you intend to run it from.
2. Open the file’s properties. Under permissions, allow it to run as a program. The label depends on your file manager.
3. Double-click the file. If you prefer the terminal, open it in the folder containing the AppImage and run the following, replacing the example filename with the actual one:

```bash
chmod +x "./Soul-of-Waifu.AppImage"
"./Soul-of-Waifu.AppImage"
```

If no window opens, running the file in a terminal can show the error. [AppImage quickstart](https://docs.appimage.org/introduction/quickstart.html).

### DEB

If your system supports DEB packages, open the downloaded package in your system’s app installer. Once installed, find **Soul of Waifu** in the application menu. If the installer reports an incompatibility, verify that the package architecture and format match your distribution. The official AppImage is another option if one is available for your computer.

## macOS

1. Open the downloaded `.dmg`.
2. If the image shows the app next to an **Applications** shortcut, drag Soul of Waifu into **Applications**. Follow any other installation instructions included in the disk image if the layout differs.
3. Launch Soul of Waifu from **Applications**. You can eject the disk image afterward.

If macOS will not open the app, read the exact message and check that your file came from the official release and matches your Mac. macOS distinguishes an unverified developer, a damaged file, and a security threat. [Apple’s guide to app alerts](https://support.apple.com/en-us/102445).

## Verify the first launch

Installation is complete when the setup wizard or the main window opens. Review the terms shown in the app. Then choose the route that applies to you:

- **Starting fresh:** follow [Quick Start](#/quick-start) until your first new character reply.
- **Migrating from 2.5.1:** select restore and open your `.sowpack`. After restoring, open a familiar character and check at least one conversation. [Backups and migration](#/backups).
- **The app opens but the character stays silent:** check whether a local model is loaded into memory or the chosen cloud model is available. [Model setup](#/llm-setup).

Before updating or uninstalling, save a fresh backup of anything you want to keep in **Settings → Backup & Migration**. If the app never opens, record the release version, installer filename, operating system, and exact error. Include them when contacting [support](#/support).
