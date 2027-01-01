# Installation guide

Experimental beta: download the Setup ZIP from the [v0.1.0-beta.2 release](https://github.com/BryanKAdams/Pikmin3DS/releases/tag/v0.1.0-beta.2). It contains an asset-free CIA and a local SD setup script. No disc data is included. Existing beta.1 users only need the new CIA; no disc transfer or recook is required. Back up saves first.

## Downloads

| File | SHA-256 |
| --- | --- |
| [Pikmin3DS-Setup-0.1.0-beta.2.zip](https://github.com/BryanKAdams/Pikmin3DS/releases/download/v0.1.0-beta.2/Pikmin3DS-Setup-0.1.0-beta.2.zip) | `dc60973911b6cd2b0343b8313dbe38aae6fc72509eed34a8dd60070351af38a8` |
| [Pikmin3DS-0.1.0-beta.2.cia](https://github.com/BryanKAdams/Pikmin3DS/releases/download/v0.1.0-beta.2/Pikmin3DS-0.1.0-beta.2.cia) | `221d4141e627b1159dd4efb1ece2e09025acba7b59061ebb6c0025429fed73e7` |

## Requirements
- A New Nintendo 3DS-family or New Nintendo 2DS-family system capable of installing homebrew titles. Original 3DS-family systems are not supported by this 124 MiB New-model build.
- Your own full, **unmodified plain USA GameCube disc image, GPIE01 revision 1** (.iso or .gcm), exactly 1,459,978,240 bytes. It must include all six movies. A trimmed or compressed image is not accepted.
- Media fingerprints: ISO SHA-256 `db013398ec77299e307ef61ec33e82b07e4b21cb676b18a0be712fe55e9775f2`. Nothing is downloaded or extracted by setup.
- Python 3.11 or later (the portable script is standard-library only). Windows is tested; macOS/Linux instructions are not independently tested.
- A FAT32 SD card with at least 1.5 GB free and additional room for saves. Back up the SD card, especially `3ds/pikmin/saves/` and `options.bin`.
- A valid DSP component from your own console at `3ds/dspfirm.cdc` for sound. It is not part of setup; the emulator-only placeholder is not suitable for hardware.

## Prepare the SD
Extract the Setup ZIP to a new folder and keep its CIA next to `setup.py`.
1. On Windows, use `Setup-Windows.cmd` and enter the ISO and SD drive. Alternatively run:
   ```powershell
   py -3 -B setup.py --iso "C:\path\Pikmin.iso" --sd "E:/" --dry-run
   py -3 -B setup.py --iso "C:\path\Pikmin.iso" --sd "E:/"
   ```
2. On macOS or Linux, replace the SD mount path with your real mount point:
   ```sh
   python3 -B setup.py --iso "/path/Pikmin.iso" --sd "/Volumes/SDCARD" --dry-run
   python3 -B setup.py --iso "/path/Pikmin.iso" --sd "/Volumes/SDCARD"
   ```
3. Check the exact output paths and confirm. Setup verifies both input files and every copied output by SHA-256. It refuses a mismatched existing file instead of overwriting it; move any old image or installer yourself only after backing it up. Existing saves, settings and DSP are untouched.
4. On the prepared SD, the disc belongs at `3ds/pikmin/game.iso` and the stock CIA at `cias/Pikmin3DS-0.1.0-beta.2.cia`. Keep a valid DSP component at `3ds/dspfirm.cdc` if you want sound.
5. Safely eject the SD and install the CIA using your console's existing homebrew title installer. This application intentionally uses title ID `000400000F426300` and replaces any title with that ID, including First Landing. Before updating, back up `3ds/pikmin/saves/` and `3ds/pikmin/options.bin`. Setup refuses a differing existing `3ds/pikmin/game.iso`; do not delete or overwrite it without a backup. Current linked QA cold-reloaded its own newly created Day 2 save, not a migrated older First Landing save; old progression migration is not verified. Confirm your backups before installation.
6. Open Pikmin 3DS. Press Start, then use Circle Pad, A and B to navigate. Use normal save prompts at sunset. Never power off while saving.

## Controls
| Input | Action |
|---|---|
| Circle Pad | Walk, aim, navigate |
| C-Stick | Guide squad |
| A | Confirm, pluck, punch, hold/release to throw |
| B | Whistle or back |
| X | Dismiss |
| Y | Map |
| L/ZL | Center camera |
| R/ZR | Zoom |
| Select | Camera angle |
| Start | Pause/menu |
| Start + Select | Exit after saving |

Use the four lower-screen tabs for squad, swarm/fling, radar, and settings. Settings include display mode, color cycling, safe bombs, gyro aim, day history and control remapping.

The application creates saves at `3ds/pikmin/saves/`. Day History keeps per-slot snapshots. If the game reports an SD problem, stop and back up your files before attempting recovery. Do not delete or replace your own saves for troubleshooting.
