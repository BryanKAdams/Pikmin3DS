# Pikmin 3DS

**Unofficial native New Nintendo 3DS port by BryanKAdamsTV.** An independent experimental native port of Pikmin Story for New Nintendo 3DS / New Nintendo 2DS XL systems. This is an engineering and support project, not an official Nintendo product.

**Status: v0.1.0-beta.2 experimental beta.** [Download the Setup ZIP and code-only CIA](https://github.com/BryanKAdams/Pikmin3DS/releases/tag/v0.1.0-beta.2). The new beta fixes invisible numbered pellets. Matched ordinary Day 1 QA routes verify the pellet on the ground and while carried, and both complete delivery. Exact non-scripted stock player passed a bounded 30-second isolated Azahar bootstrap, with DSP HLE initialization and newly generated GPU shader cache; expected fresh-profile and emulator service diagnostics only, no critical diagnostics. Stock gameplay input/pixels and physical hardware were not tested. The exact beta.1 linked QA previously completed Day 1-to-Day 2 save and cold reload and Forest stereo fixtures. No current physical-console or complete campaign validation.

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
