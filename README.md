# HabitTracker

A daily habit and focus app for Windows, with a roaming pet, timer scenes and simple tools for everyday life. No coding needed to set it up.

> 🚧 Work in progress. New features are added now and then, so check back for updates.

## What it does
- Daily habits, a focus timer and break reminders
- Timer scenes: boxer, sakura, iceberg and drifting car, each with its own break scene
- A roaming pet (cat, dog, penguin and more) with toys
- Water tracker, diary, skill tracker and decision helper
- Breathing guide, desk stretch and sleep wind-down
- Lofi and white noise for focus
- Boxing quiz fight: turn your notes into questions with any AI and fight "Your Professor"
- Your own cartoon avatar (optional camera, nothing is uploaded)
- Themes, fonts, text size and app icons you can change
- Syncs between 2 PCs with OneDrive, Google Drive or Dropbox
- 30, 60 or 120 fps animations, plus a Low power mode for older PCs
- Back up, move, reset or delete your data from Settings

## Light on your PC
Measured in Windows Task Manager with the app open, on a Ryzen 7 5700X PC with 16 GB RAM and an RTX 3060 Ti:

| Setup | Memory | CPU |
|---|---|---|
| App open, no pet | about 37 MB | about 1% |
| Max settings, desktop pet on | about 38 MB | about 4% |

For comparison, Chrome used about 630 MB and Discord about 300 MB on the same PC. The installed app is about 15 to 20 MB on disk, and your data is a small file.

On an older PC the CPU share will be higher, so it also has settings made for low-end machines:
- **Low power mode** (Settings > Animations): 30 fps, calmer animations, no pet.
- **Hidden pages sleep**, so only what you can see is animated.
- **Storage used** (Settings): see and clean up the space the app uses.
- **Performance check** (Settings): coming soon, it will measure your own PC and recommend a setting.

Results differ between PCs. Tell us what you see on yours.

## How to install (about 5 minutes)
1. Download **HabitTracker-share.zip** and extract it (right-click, Extract All).
2. Double-click **Installation.bat** and press **1**. It shows the download size of each part first, and you choose Lite or Standard.
3. Follow the questions. It sets everything up and offers a desktop shortcut.
4. Open the app from the shortcut. Need help? Open **How to install.html**.

To remove everything it installed, run Installation.bat again and press **2**.

## Requirements
Windows 10 or 11. The installer helps you get Python if it is missing.

## Privacy
Everything stays on your PC. The camera is optional, only on when you allow it, and photos are never saved.

## Troubleshooting
- "Unknown publisher" warning: click More info, then Run anyway.
- The pet does not show: Settings > Roaming pet.
- Something went wrong while installing: send the Installation log.txt file.
- Missing a new feature: download the newest zip and run Installation.bat again.

## Licence
Personal use only.
