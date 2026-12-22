# Belmont's Curse Mods — full game 1.1.0

**Recommended on Retroid Pocket Nova — Peanuts Native.** The updated NG+ mod and Speed cheat worked in both Peanuts Native and EdenNova. Peanuts appeared smoother and more efficient in limited testing. A full playthrough on Peanuts with this update hasn't been completed.

Use the **full Switch game 1.1.0** with title ID `0100BA4026E94000` and executable build ID `0F1169AA7D0FA4529C861F96ADEC306E`. The demo and other updates use different code. Native Switch hardware hasn't been validated. No game files, RomFS overrides or builders are included.

## Installation and updates

1. **Back up your saves** before using NG+ or Relic Toggle. Quit the game before changing executable mods.
2. If upgrading, disable the old `NGPlus-v15` and `Speed-v1` executable mods. Disable older NG+ RomFS menu overrides too. Remove duplicate credits, fast-travel, video and RenderScale add-ons when using the integrated fixes. Leave your other working mods in place.
3. Extract the collection ZIP. Import only the named folders you want, one at a time. Each mod folder contains `exefs`. The Speed folder contains `cheats`. If using the standalone ZIPs, skip those same components in the collection.
4. **Peanuts Native** — Hold the game cover, open **Mods & Cheats** and choose **Add**. Select a named folder or one of the standalone ZIPs. Enable the desired mods and let Peanuts build the game with the new selection. If you used the old Speed mod, make sure this build excludes it.
5. **EdenNova** — Extract any standalone ZIPs first. Use the game's folder importer to select each named folder directly. For Speed, choose `Speed-v1-Cheat` as shown below. Fully restart after changing executable mods.

Set the emulator aspect ratio to 4:3 when using the 4:3 mod. Manual Zoom requires that mod. The six regular components have no overlapping patch ranges. **Never enable Relic Restore Three with Relic Toggle.** See the recovery steps below before changing an expanded-relic save.

## Components

| Folder | Behavior | Requirements / notes |
| --- | --- | --- |
| `4x3 v5 (1.1.0)` | Expanded 1280x960 framing; menu, camera, title/loading, video, fast-travel and credits fixes | Emulator aspect ratio 4:3; added vertical view can reveal unfinished scenery |
| `RenderScale Fix v3 (1.1.0)` | Keeps internal render scale at 1.0 at startup and through runtime scale changes | Independent of aspect ratio; higher GPU load; does not change the emulator's resolution multiplier |
| `Manual-Zoom v3 (1.1.0)` | R3 toggles expanded framing and a closer, original-height view on tracking cameras | Requires 4:3; excludes static/fixed and rail cameras; existing R3 game actions remain active |
| `NGPlus-v15-Peanuts-r1` | True-ending NG+ with an R prompt and destination menu | Same patch for Peanuts Native and EdenNova. Choose an empty destination. |
| `Speed-v1-Cheat` | Toggles Rose's normal movement between 1× and 2× | Disable the old Speed executable mod. See the cheat instructions below. |
| `Relic-Toggle-v1` | Toggle owned relics individually in the collection grid; up to 45 active | Native confirm/equip button; see save and uninstall requirements below |
| `Relic-Restore-Three` | Recovery/uninstall companion for expanded relic saves | Use only with Relic Toggle disabled; see procedure below |

## Speed cheat

Select the **`Speed-v1-Cheat`** folder in EdenNova. It must have `cheats` directly inside it. Peanuts Native accepts the same layout.

```text
Speed-v1-Cheat/
└── cheats/
    └── 0F1169AA7D0FA452.txt
```

Toggle **Rose Movement Speed 2x** in the game's cheat list. In Peanuts Native you can toggle it from the in-game Mods panel without rebuilding. If Rose still moves at double speed with the cheat off, check that the old `Speed-v1/exefs` mod is disabled and relaunch a build without it.

Only Rose's normal movement changes. Speed bonuses apply before the multiplier. Enemy speed and global timing stay the same. The cheat does not edit saves.

## NG+ details

The r1 patch fixes a Peanuts Native build failure by changing how v15 stores pickup data and text. It keeps the same eligibility, carryover and reset rules on both emulators.

Highlight a save that has reached the **true ending**, press **R**, choose an **empty destination**, and confirm. Eligibility uses the selected save's true-ending record, not its displayed collection percentage or profile-wide unlocks. Ordinary X Duplicate remains available. The source save is retained.

NG+ keeps retained equipment, permanent upgrades, other purchased talents, collection pickup records, tutorial/codex knowledge, and elapsed time. Cleanup keeps one copy of each retained item ID; different weapon tiers remain separate. Level, traversal, story, map exploration, and other world state reset. Story quest pickups reset so they can be obtained again.

Cursed Flame replaces Absolution, starts equipped, and resets its purchased Big Fireball upgrade and Works of Mercy progress. Other Works of Mercy carry over. The intro startup path is retained. NG-only guards suppress repeated health/mana upgrade grants and force-duplicate equipment grants.

Creating NG+ enables custom balance: **0.5x damage dealt, 3x enemy/trap damage received, and 3x XP**. These settings are shared across the profile and remain editable in-game. Installation itself does not edit saves or preferences. Disabling NG+ does not automatically revert previously selected profile-wide balance settings or remove saves already created.

## Relic Toggle and safe removal

Select an owned relic in the collection grid and press the normal confirm/equip button to toggle it on or off. Up to 45 relics can be active. The grid's equipped marker is authoritative: the original three header slots remain visible and show only the first three positions. There is no equip-all shortcut or automatic equipment. Normal relic effects and restrictions still apply.

Extra equipped selections are stored in the existing `equippedCharmItems` save list. This differs from the PC reference's separate configuration and vanilla-compatible three-entry saves. **Do not simply disable Relic Toggle and load an expanded-relic save in the unmodified game.** Keep a backup.

To uninstall safely:

1. Disable Relic Toggle and enable **Relic-Restore-Three** instead.
2. Fully restart, load each affected save, and save normally.
3. Quit, then disable Restore Three.

Recovery keeps the first three equipped positions and removes extra equipped selections; owned relics remain in inventory. It supports normal three-entry saves and Relic Toggle's 45-entry saves. Recovery has passed static checks but has not been confirmed in-game. Never enable both relic patches together.

Some relic combinations may expose base-game effect-cleanup bugs. The PC reference documents an Eldritch Talisman/defense-relic black-screen issue and a fix; that PC fix is **not** included here. Testing did not cover every relic combination or removal scenario.

## Testing, known reports, and support

Earlier versions were used for a full playthrough and an NG+ playthrough with the original Speed mod. The revised NG+ patch and Speed cheat received shorter in-game checks on both Peanuts Native and EdenNova. The performance recommendation reflects those observations. Feedback is welcome, though further testing and fixes aren't guaranteed.

One doppelganger post-fight progression lock was reported: the boss dissolved but no absorption orb appeared, and pressing R did nothing. A replay test **did not reproduce it**; the cause remains unconfirmed and is not established as a mod defect. The workaround that resolved the original occurrence was to exit fully, temporarily disable the mods, replay the fight, save after progressing, then exit, re-enable the mods, and restart. This is a reported workaround, not a confirmed underlying fix.

Some large rooms may have performance hiccups. Expanded framing may expose unfinished scenery. Credits/menu letterboxing can retain the game's background color. Manual Zoom may need further testing on script-controlled cameras.

Please report issues at https://github.com/lemonacle/belmonts-curse-mods/issues with the game/build ID, emulator/device, enabled mods, exact location or menu sequence, reproduction steps and screenshots. Where practical, compare with the relevant mod disabled. Do not upload game dumps, keys or private saves. NG+ and relic saves require the precautions above when changing enabled mods.

## Credits and license

The relic mod used **Charms Unlimited by kkyleeb21** as a behavioral reference:
https://www.nexusmods.com/castlevaniabelmontscurse/mods/37

This is an independent Switch implementation, not a redistribution or binary port of the PC plugin. No PC reference DLL code or assets are included. The Switch implementation uses native expanded relic/save arrays; it does not reproduce the PC mod's configuration-file persistence, equip-all shortcuts, automatic equipment, or PC-specific bug fixes. Credit for the PC mod remains with kkyleeb21; its files retain their own permissions and are not covered by this collection's MIT license.

Original patches and documentation in this collection: copyright 2026 lemonacle, MIT licensed; see the single root LICENSE. Game names identify compatibility; this project is not affiliated with the developers or publishers.

Repository: https://github.com/lemonacle/belmonts-curse-mods
The demo patch remains in the historical demo release and must not be used with these full-game mods.
