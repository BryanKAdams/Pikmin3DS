# Changelog

## 0.1.0-beta.2 (experimental beta)
- Fix invisible numbered pellets by preserving the exact animated material alpha without relying on the first PICA feedback stage.
- Actual normal Day 1 Azahar QA shows the original numbered pellet on the ground and while carried; both old and new runs complete Onion delivery and pluck three Pikmin.
- Same SDK 0.2.0 native player, title ID, installed disc data and save layout. Existing beta.1 users only need the new CIA.

## 0.1.0-beta.1 (experimental beta)
- Standalone native PICA200 Story candidate linked to SDK 0.2.0 native-v2.
- Independently authored enum translations in renderer and model adapters; 80/80 semantic comparisons against original outputs pass. No legacy GX adapter introduced.
- Original game media loaded from the user's full USA revision 1 image.
- Lower-screen squad, swarm, radar and settings; save history and remapping.
- Independent portable setup script validates exact media and code-only CIA before copying; safeguards existing saves and rejects mismatched existing outputs.
- Asset screening passed for the exact current candidate. The final linked QA build completed ordinary Day 1-to-Day 2 gameplay, save and cold reload, plus a 100-Pikmin Forest stereo fixture. The separate exact stock player passed 30 seconds of isolated bootstrap/DSP/GPU shader-cache smoke, without unexpected critical diagnostics; input and pixels were not confirmed. No current physical-device or complete campaign validation.
