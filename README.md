# Belmont's Curse Mods

[**Download the collection for the full game 1.1.0**](https://github.com/lemonacle/belmonts-curse-mods/releases/latest) · [Installation and save precautions](games/castlevania-belmonts-curse/full-1.1.0/README.md)

**Peanuts Native is recommended on the Retroid Pocket Nova.** In limited testing with these mods, it appeared to run more smoothly and efficiently than EdenNova. The revised NG+ mod and Speed cheat worked on both emulators. Testing on Peanuts Native hasn't covered a full playthrough.

## What's included

Choose any combination of the 4:3 framing fix, RenderScale Fix, Manual Zoom, New Game+, Relic Toggle and a switchable 2× movement speed cheat for Rose. Manual Zoom requires 4:3. **Relic Restore Three is for recovery only. Never enable it alongside Relic Toggle.**

## Updating NG+ and Speed

- **NG+** — Use `NGPlus-v15-Peanuts-r1` on both emulators. It fixes the Peanuts build failure and keeps the v15 carryover rules. Back up saves and disable the previous NG+ patch and any older NG+ RomFS overrides first.
- **Speed** — Disable the old `Speed-v1` executable mod. In Peanuts, let the game build without it once if needed. Import `Speed-v1-Cheat` and toggle **Rose Movement Speed 2x**. In EdenNova, select the folder that directly contains `cheats`. [See the folder layout and emulator instructions](games/castlevania-belmonts-curse/full-1.1.0/README.md#speed-cheat).

The release includes a complete ZIP and separate NG+ and Speed ZIPs for upgrades. Install each component only once.

## Compatibility

Use the Switch full game **1.1.0**, title ID `0100BA4026E94000`, executable build ID `0F1169AA7D0FA4529C861F96ADEC306E`. The mods use `.pchtxt` files. Speed uses a build-specific cheat file. No game files, RomFS overrides or builders are required for this collection. Native Switch hardware hasn't been validated.

## Demo files

The demo **1.0.0** 4:3 patch remains in the [historical release](https://github.com/lemonacle/belmonts-curse-mods/releases/tag/belmonts-curse-v1). Its title and build IDs differ from the full game; see the [version notes](games/castlevania-belmonts-curse/README.md). The legacy demo RenderScale builder is retained under `tools/` for users with their own matching dump. It is not needed for the full-game collection.

## Testing and support

Earlier versions were used for a full playthrough and an NG+ playthrough. Testing of this update was more limited. The [collection README](games/castlevania-belmonts-curse/full-1.1.0/README.md) covers known issues and save handling. Feedback is welcome, though further playthroughs and fixes aren't guaranteed.

Please [report issues](https://github.com/lemonacle/belmonts-curse-mods/issues) with the game/build ID, emulator version, device, enabled mods, and exact room or menu sequence. Include screenshots and reproduction steps where possible. For display issues, include the aspect-ratio and resolution settings. Follow the NG+ and relic save precautions in the collection README before changing enabled mods. Redact personal paths from logs and keep private saves, dumps, and keys out of reports.

## Credits and development notes

Relic Toggle used **[Charms Unlimited by kkyleeb21](https://www.nexusmods.com/castlevaniabelmontscurse/mods/37)** as a behavioral reference. The Switch version is an independent implementation with different save handling; it includes no PC plugin code or assets. The collection README explains the differences and credits.

For proposed fixes or build adaptations, see the [contributor notes](docs/CONTRIBUTING.md). Camera inspection reports remain alongside the full-game patches; internal scene names may contain spoilers.

Original patches, scripts, and documentation are MIT licensed; see [LICENSE](LICENSE). Referenced projects retain their own licenses. This repository is not affiliated with the game's developers or publishers.
