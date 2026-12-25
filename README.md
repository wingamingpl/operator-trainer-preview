# TAC-OS Preview

This repository holds the online settings for the **preview (tester) builds** of **TAC-OS** (called Operator Trainer before 2.0.0), an in-game mod menu for OPERATOR made by **WindowsExpert**.

Tester builds let players try a new version before it's released. They can have bugs, and options can change or be removed before the release.

**Download tester builds and the mod on Nexus Mods only.** This repository doesn't contain the mod itself.

## How tester builds work

- They follow the same rules as the normal version: the menu is locked in public lobbies you don't host, and every option only affects your own game.
- They only work while testing is open. When a tester build is replaced or testing ends, it stops working and asks you to download the newer one, or the normal version.
- Your settings are shared with the normal version, so you can switch back at any time.

## What these files are for

Tester builds read these small text files when the game starts and every few minutes:

| File | What it does |
|---|---|
| `min-version` | The oldest tester build that still works. Older ones ask you to update. |
| `allowed-hashes` | Fingerprints of the official tester builds. Edited or re-uploaded copies don't work. |
| `update-reason` | Shown in the menu when a newer tester build is required. |
| `announcement` | A message that pops up when you load into your first map, for example what to test. |
| `whats-new` | The "What's new" section of the menu's News page. |
| `known-issues` | The "Known issues" section of the News page. |
| `config` | Settings such as switching testing on or off, or making options temporarily unavailable. |

## Privacy

The mod only **downloads** the files in this repository. Like every internet connection, this shows your IP address to GitHub.

Tester builds send the same data as the normal version:

- **Performance stats** are sent every 15 minutes while you play a map. They have your FPS, the map, the options that are on, your graphics card, processor, memory and screen size, and a random id. They are on by default. You can turn them off in **Settings > Help & Bugs > Send Performance Stats**.
- **Bug reports, votes and ratings** are only sent when you press the button. A bug report has the last 60 lines of your mod loader's log, which can also hold lines from your other mods.

The mod doesn't add your name, email, Steam name or Steam ID to these. The full [privacy policy](https://github.com/wingamingpl/operator-trainer/blob/main/PRIVACY.md) says where the data goes and how long it is kept.

## Reporting bugs

That's what tester builds are for. Please report bugs in the **Bugs** tab of the mod's Nexus Mods page and say it's the tester build. Include your log file (`MelonLoader\Latest.log` or `BepInEx\LogOutput.log`, or use Settings > Copy Log to Desktop) and which mod loader you use.

## Terms of use

TAC-OS is made by WindowsExpert. All rights reserved.

- Don't modify the mod, decompile it to change it, or remove or bypass its safety checks.
- Don't re-upload or redistribute it, original or modified.
- Official downloads are only available on Nexus Mods.
