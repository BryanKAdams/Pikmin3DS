# Pikmin 3DS

**Unofficial native New Nintendo 3DS port by BryanKAdamsTV.** An independent experimental native port of Pikmin Story for New Nintendo 3DS / New Nintendo 2DS XL systems. This is an engineering and support project, not an official Nintendo product.

**Status: v0.1.0-beta.1 experimental beta.** [Download the Setup ZIP and code-only CIA](https://github.com/BryanKAdams/Pikmin3DS/releases/tag/v0.1.0-beta.1). The initial beta uses SDK 0.2.0 native PICA200 path. The final linked QA player built from the revised source has reached Story gameplay, ordinary Day 1-to-Day 2 save and cold reload, and a separate Forest stereo QA fixture. The distinct stock player completed a 30-second isolated bootstrap smoke with DSP/GPU shader cache initialization and no unexpected critical diagnostics; stock controls and visible frames were not independently verified. No current physical-console or complete campaign validation.

[Installation guide](docs/GUIDE.md) | [Testing](docs/TESTING.md) | [Discord](https://discord.gg/WD84X5wzyX)

## Animated First Landing HOME banner preview

![Spinning Olimar and Pikmin on the custom First Landing HOME menu banner](docs/media/Pikmin3DS-FirstLanding-HOME-preview.gif)

[Watch the silent 12-second video](https://github.com/BryanKAdams/Pikmin3DS/releases/download/v0.1.0-beta.1/Pikmin3DS-FirstLanding-HOME-preview.mp4). This is a PC-rendered preview of the custom animated HOME banner from Bryan's separate private First Landing CIA, not physical-console footage. The stock public beta CIA remains asset-free with its generic HOME banner; this optional showcase is video only, not installable artwork or game data.

## Features and scope
- Start from the original title, select a file, play Story and save at sunset.
- Original area maps and game media loaded from a disc image supplied by the player.
- Bottom-screen squad controls, swarm/fling controls, live radar and settings.
- Standard, wide and stereoscopic display modes on compatible New systems.
- Per-day save history, controller remapping and optional gyro aim.

See [installation](docs/GUIDE.md), [testing and limitations](docs/TESTING.md), [change history](CHANGELOG.md), and [third-party notices](THIRD-PARTY-NOTICES.md).

Bring your own full USA GPIE01 revision 1 disc image and valid DSP component from your own console. Do not attach game images, extracted assets, keys, DSP firmware, personal saves or private builds to issue reports.

*Pikmin* and Nintendo are the property of their respective owners. This project is unaffiliated with Nintendo. This support repository is separate from the private player source. Development uses extensive AI coding assistance. See [rights](RIGHTS.md). The support documentation and any future release do not grant rights to Nintendo materials.
