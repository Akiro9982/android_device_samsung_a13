# Updating

No format is needed between builds on Galaxy A13 4G (SM-A135F / SM-A135M).

## OTA (recommended)
**OTA updates only work with the LineageOS Recovery installed.** If you have TWRP, OrangeFox or any other recovery, the phone reboots into that recovery and nothing gets installed. Flash the LineageOS Recovery from the download page first: https://github.com/Akiro9982/ota/blob/main/download/a13.md

1. Settings > System > Updater.
2. Tap the refresh button, then **Download** and **Install** on the new build.
3. The phone reboots to the recovery, installs the update and boots back by itself.

The Updater only shows builds for your phone. When an incremental package exists for your current build, only the changes are downloaded, otherwise the full zip.

## Manual
1. Download the new zip for your phone: https://github.com/Akiro9982/ota/blob/main/download/a13.md
2. Power menu > Restart > Recovery.
3. **Apply update** > **Apply from ADB**, then on the PC:
```
adb sideload lineage-24.0-<date>-UNOFFICIAL-a13.zip
```
4. **Reboot system now**.
