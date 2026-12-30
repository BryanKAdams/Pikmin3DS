# Third-party notices and release boundary

This independent project is not affiliated with Nintendo. Nintendo's names, trademarks, game assets, music and firmware remain the property of their respective owners. No disc image, firmware, extracted game media, private source or saved game belongs in public distribution.

## Game-side source provenance
- Open Nectar (Pikmin native PC/mobile port): https://github.com/SSunnKing/Open-Nectar---Pikmin-Native-PC-Mobile-Port. The original import was commit `6319c3e354be280ab796f2c2e2504e185ce8cf96`; the local source snapshot tracks `d6775380e90843a3c0fb757f7db3a3058e7606ce`. The imported contributions retain their CC0 1.0 notice; CC0 applies only to rights held by the contributor and does not confer rights over other parties' materials.
- NextOS Elite contributors (2026) software JAudio renderer via https://github.com/NextOs-Ports/pikmin-nextos, adapted in Open Nectar. The renderer retains the MIT license. The complete `NEXTOS-MIT.txt` notice must accompany any permitted distribution containing it.

## Native SDK and linked third parties
- The current 0.2.0 candidate links the four native-v2 archives, not the optional GameCube GX renderer. This is a technical result, **not** a license conclusion.
- Native components have individual license and provenance records. Bryan has confirmed dual-license permission for his own authored SDK code only, not third-party or uncertain material. Narrow ambiguous enum mapping code was independently replaced and the semantic behavior was tested; the final linked archive/source and notices audit remains a publication gate. The absence of legacy GX and original assets does not remove copyright or corresponding-source obligations.
- Aurora-derived portions retain Luke Street's MIT notice; Citro3D-derived portions retain fincs' zlib notice. libctru and any linked runtime libraries retain applicable notices. The exact selected-source and correspondence review is incomplete.
- This unpublished local candidate is held pending final review of permissions and the exact packaged build. A GPL license text and attributions alone do not clear the necessary matching-source obligations. Public support documentation does not distribute the executable.

## Installer and HOME art
The setup script independently validates and copies files the owner provides; it makes no network requests. It contains no game data. The existing package script generates the simple geometric HOME badge and banner and a silent audio file, without original artwork or music.
