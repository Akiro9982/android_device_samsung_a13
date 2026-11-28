# Installation (Galaxy A13 4G, SM-A135F / SM-A135M)

**Only for SM-A135F / SM-A135M.**

**This wipes all data on the phone, including internal storage. Back up first.**

## What you need
- A Windows PC with [Odin3](https://xdaforums.com/t/patched-odin-3-13-1.3762572/) and the [Samsung USB drivers](https://developer.samsung.com/android-usb-driver)
- `adb` from [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools). Extract the zip, open a terminal (cmd) in that folder.
- A good USB cable, the phone charged above 50%
- A13 [bootloader unlocked](Unlocking-the-Bootloader)
- A stock patched vbmeta, or the stock firmware to make one (see step 1)

## Download
Open the A13 download page: **https://github.com/Akiro9982/ota/blob/main/download/a13.md**

That page always has only the latest build. Download these two files from it:
- `lineage-a13-recovery.tar.md5` (LineageOS Recovery)
- `lineage-24.0-<date>-UNOFFICIAL-a13.zip`

Check that both names have `a13` in them.

## 1. Patched vbmeta
The Galaxy A13 4G needs **a stock vbmeta with verification turned off** (a "stock patched vbmeta"). A generic disabled vbmeta or "vbmeta disabler" image (made with `--flags 3`) does not flash on the Galaxy A13 4G, and no vbmeta comes with the recovery.

**Already have one?** If you already flashed a stock patched vbmeta for your current firmware (for example for a One UI port ROM or any other custom ROM), or someone in the group shared one for your exact build number, use it and go to [step 2](#2-flash-the-recovery).

**Dont have one?** Make it once:
1. On One UI, open Settings > About phone > Software information and write down the **Build number**.
2. Download the stock firmware with exactly that build number for your model (SM-A135F or SM-A135M), from [samfw.com](https://samfw.com) or with [Bifrost](https://github.com/zacharee/SamloaderKotlin). Extract the firmware zip.
3. Open the `BL_...tar.md5` file with [7-Zip](https://www.7-zip.org) (right click > 7-Zip > Open archive) and copy `vbmeta.img` out of it. If it is not in BL, look in `AP_...tar.md5`.
4. If the file is `vbmeta.img.lz4`, decompress it with [lz4 for Windows](https://github.com/lz4/lz4/releases) (`lz4_win64_*.zip`):
```
lz4 -d vbmeta.img.lz4 vbmeta.img
```
5. Install [Python](https://www.python.org/downloads/) (tick "Add python.exe to PATH" in the installer) and download [`patch-vbmeta.py`](https://github.com/WessellUrdata/vbmeta-disable-verification/releases/latest) into the same folder.
6. Open a terminal in that folder and run:
```
python patch-vbmeta.py vbmeta.img
```
It prints `Patching successful.` The file is patched in place.
7. Make a tar for Odin:
   - Windows: right click `vbmeta.img` > 7-Zip > Add to archive. Archive format **tar**, name it `patched-vbmeta.tar`. OK.
   - Linux/macOS: `tar --format=gnu -cf patched-vbmeta.tar vbmeta.img`

No Python? Open `vbmeta.img` in [HxD](https://mh-nexus.de/en/hxd/), press Ctrl+G, type `7B` (hex), change the `00` there to `03` and save. That is the same thing the script does.

## 2. Flash the recovery
1. Power off the phone. Hold Volume Up + Volume Down and plug in the USB cable. Press Volume Up once to continue to Download mode.
2. Open Odin. The box at the top left turns blue (COM).
3. Click **AP** and select `lineage-a13-recovery.tar.md5`.
4. Click **USERDATA** and select your `patched-vbmeta.tar`. Leave BL, CP and CSC empty.
5. Open **Options** and untick **Auto Reboot**.
6. Click **Start**. Wait for **PASS**.
7. Hold Volume Down + Power until the screen turns off. As soon as it turns off, switch to Volume Up + Power, with the USB cable still plugged in. Release when the LineageOS Recovery screen shows up.

**Do not let the phone boot into One UI before this.** One UI puts the stock recovery back and you need to start from step 2 again.

If Odin fails on vbmeta, the vbmeta is not from your exact build number. Go back to step 1.

## 3. Format data
1. In the recovery, select **Factory reset** > **Format data/factory reset**, confirm.
2. Go back to the main menu.

Touch works in the recovery. Volume keys and Power work too.

## 4. Install the ROM
1. Select **Apply update** > **Apply from ADB**.
2. On the PC, in the platform-tools folder, run:
```
adb sideload lineage-24.0-<date>-UNOFFICIAL-a13.zip
```
Write the real file name (or drag the zip into the terminal). On Windows, if it says `adb` is not found, use `.\adb`.

3. The PC shows a percent and stops at around 47%. That is normal. Wait until the phone says it is done.
4. Select **Reboot system now**.

The first boot takes up to 10 minutes. GApps are already included, do not flash a GApps package.

From now on the ROM writes its own vbmeta on every update, you dont need the patched one again.

## Differences on the Galaxy A13 4G
Everything on [Features](Features) works on the Galaxy A13 4G, except:
- Auto brightness uses the front camera; the A13 has no usable light sensor.

## Next updates
See [Updating](Updating). You never need to repeat this page for updates.

## Going back to stock
Flash a full stock firmware for SM-A135F / SM-A135M with Odin (BL, AP, CP, CSC, not HOME_CSC).

