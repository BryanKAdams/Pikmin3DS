# Third-party notices and release boundary

This independent project is not affiliated with Nintendo. Nintendo's names, trademarks, game assets, music and firmware remain the property of their respective owners. No disc image, firmware, extracted game media, private source or saved game belongs in public distribution.

## Game-side source provenance
- Open Nectar (Pikmin native PC/mobile port): https://github.com/SSunnKing/Open-Nectar---Pikmin-Native-PC-Mobile-Port. The original import was commit `6319c3e354be280ab796f2c2e2504e185ce8cf96`; the local source snapshot tracks `d6775380e90843a3c0fb757f7db3a3058e7606ce`. The imported contributions retain their CC0 1.0 notice; CC0 applies only to rights held by the contributor and does not confer rights over other parties' materials.
- NextOS Elite contributors (2026) software JAudio renderer via https://github.com/NextOs-Ports/pikmin-nextos, adapted in Open Nectar. The renderer retains the MIT license. The complete `NEXTOS-MIT.txt` notice must accompany any permitted distribution containing it.

## Native SDK and linked third parties
- The current 0.2.0 candidate links the four native-v2 archives, not the optional GameCube GX renderer. This is a technical result, **not** a license conclusion.
- The SDK owner has identified his own SDK work as dual-licensed. The existing local SDK tree includes GPL-marked versions of owner-authored native files; the owner's alternate licensing applies only to material he has rights to license. Individual third-party source provenance and notices remain applicable. The replacement candidate independently authored the enum translation semantics in the local renderer/model adapters and matched 80/80 original outputs. This is not itself a grant of rights over third-party code.
- Aurora-derived portions retain Luke Street's MIT notice; Citro3D 1.7.1-derived portions retain fincs' zlib notice. libctru 2.6.2 retains its complete release license. GCC 15.1.0 C/C++ target libraries (devkitARM r66) retain the full GCC Runtime Library Exception 3.1 and GPLv3 text, applicable to eligible runtime files. The embedded C/math runtime is newlib 4.5.0; the complete COPYING.NEWLIB notice is included, together with the full COPYING.LIBGLOSS notice for the libsysbase members from devkitARM's newlib 4.5.0.20241231 patch. See [GCC runtime license](https://gcc.gnu.org/onlinedocs/libstdc++/manual/license.html), [libctru 2.6.2](https://github.com/devkitPro/libctru/tree/v2.6.2), [Citro3D 1.7.1](https://github.com/devkitPro/citro3d/tree/v1.7.1), and [devkitARM r66 newlib patch](https://github.com/devkitPro/buildscripts/blob/devkitARM_r66/dkarm-eabi/patches/newlib-4.5.0.20241231.patch). Credit Dave Murphy for the historical libsysbase contribution. The package includes the exact full retained upstream notice texts for these versions; this does not itself establish the rights of every other selected source.
- The final scoped exact-link/source review found no remaining concrete external GPL implementation after independent enum semantics replacement. Bryan explicitly confirmed his own-code dual-license authorization. Open Nectar references a ReverbPB hardware wire layout; the actual software mixer retains NextOS MIT attribution, and no Dolphin mixer implementation was identified in the actual linked source. This evidence supports this scoped release decision, not a guarantee about all possible rights claims. The retained historical GPL license text, MIT/CC0/zlib notices and owner license do not override any independently held third-party rights. Public support documentation does not distribute the executable.

## Installer and HOME art
The setup script independently validates and copies files the owner provides; it makes no network requests. It contains no game data. The existing package script generates the simple geometric HOME badge and banner and a silent audio file, without original artwork or music.

## Exact target runtime verification
The actual final link map and pinned SDK toolchain archive SHA-256 values identify these linked versions and archive members. The rechecked toolchain binaries and version headers match the SDK's existing pins.

| Linked archive | Extracted members | SHA-256 |
| --- | ---: | --- |
| libctru.a (2.6.2) | 56 | e4af2d2e9dfca59100920781b8d860aa8f28313fc7e5959ebe4b2010be21e258 |
| libcitro3d.a (1.7.1) | 13 | 3f34eff859c1f1e60ebe597b6df9cf5e5e74563d9e64ca01a7b3292fde63016a |
| libstdc++.a (GCC 15.1.0) | 35 | 13db93715775f7574e8e26ab2727f00f2fcc2b6c2dd87bc4b4d2ff03b13c5643 |
| libgcc.a (GCC 15.1.0) | 16 | 2f79f84c27ce67a06c12f257736b1a5b30269b0027595065ed58515c96cc1d8f |
| libm.a (newlib 4.5.0) | 30 | 76e480a0b7223962e96084637ce12dd349b273fd67a8fe1f9ae4d76df9216384 |
| libc.a (newlib 4.5.0) | 129 | 1fb317da57ebcf2b6f4fb22b8f88e6c8f03e70aa2a86fc127f8f1529dacfa09e |
| libsysbase.a (newlib 4.5.0, devkitARM r66) | 26 | 7eaa3309ac86d96eba82f688f2f75f3e23eb48188ecb46f1221d254c9a0e8e96 |

Applicable complete upstream notice files are included without alteration: GCC-15.1.0-Runtime-Exception.txt, SDK-GPL-3.0.txt (the full GPLv3 text also referenced by the GCC exception), libctru-license.txt, newlib-4.5.0-COPYING.NEWLIB.txt, newlib-4.5.0-COPYING.LIBGLOSS.txt, and the existing Citro3D zlib and Aurora MIT notices. The specific runtime archive versions and patch match an independently documented existing local dependency audit; the 26 selected libsysbase members match that audited set. The toolchain executables and libraries themselves are not distributed in this installer.
