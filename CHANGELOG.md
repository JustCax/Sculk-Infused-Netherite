# Changelog

Notable changes to Sculk-Infused Netherite are recorded below.

## 1.2.1 — Minecraft 26.2 Fabric and NeoForge

- Wardens now drop 1–3 Vibration Cores, and Ancient City chests can also contain one. Existing cores keep their name and texture.
- Craft an Attuned Echo Shard with four Phantom Membranes, four Vibration Cores, and one Echo Shard.
- Find the first Sculk-Infusion Smithing Template in an Ancient City chest. Duplicate it with one existing template, seven Sculk, and one Echo Shard.
- Updated the in-game Sculk Guide to show the loot sources and recipes.
- Fabric and NeoForge now follow the same progression.

This update applies to Minecraft 26.2. The Minecraft 1.21.1 builds remain on 1.2.0.

---

## 1.2.0 - QA HAUL Update

A platform-expansion and quality update. The **15-level Infusion System and 135 abilities arrived in 1.1.0**, not in this release.

### Platform and dependency support

- Added **Minecraft 1.21.1 Fabric** support alongside the existing NeoForge port.
- Added **Minecraft 26.2 Fabric and NeoForge** builds.
- Adapted Warden Ring accessories: **Accessories** on 1.21.1, **Trinkets Updated** on 26.2 Fabric, and **Curios** on 26.2 NeoForge.
- Added mod-owned Deep Dark crafting materials on 26.2 to replace unavailable Deeper and Darker ingredients.

### Guide, interfaces, and progression clarity

- Expanded the in-game **Sculk Guide** with clearer recipes, item explanations, abilities, and enchantment information.
- Improved the **Ability GUI**, including ordinary player-inventory access and ability descriptions.
- Corrected **Sculk Workbench recipe views** in supported JEI/REI integrations.
- Fixed **Stabilization previews** to show consistent equipment before and after upgrading.
- Corrected recipe previews of **Infusion Vessel charges** for Stabilization costs.
- Updated guide terminology and Sonic Aegis acquisition/repair instructions.

### Gameplay and presentation fixes

- Improved Sonic Aegis interactions and the representation of **Cracked Sonic Aegis** (obtained after absorbing one Warden sonic boom; repaired with an Echo Shard at the Sculk Workbench).
- Corrected **Quieting Sigil** right-click behavior where it interfered with ordinary interactions.
- Improved Infusion Vessel charging where affected.
- Corrected smithing template duplication recipes in the 26.2 builds.
- Restored or corrected sculk advancement backgrounds and other UI visuals.
- Improved armor appearance, equipment display, and supported client/runtime compatibility.

### Recipe-viewer coverage

- **JEI:** integration for all four 1.2.0 builds.
- **REI:** integration for 1.21.1 Fabric and NeoForge.
- Automated tests, client testing, and server runtime checks were completed during development, as reported by the project owner. This changelog does not claim specific test counts or provide independent build logs.

See [v1.2.0 release notes](docs/RELEASE_NOTES_1.2.0.md) for the supported-build matrix and installation guidance.

---

## 1.1.0 - The Infusion Update

The headline progression release. Sculk-Infused equipment stopped being a one-time upgrade and became a growing equipment system.

### Added

- **15 Infusion Levels** for every Sculk-Infused weapon, tool, and armor piece.
- **135 cumulative Infusion abilities** across the nine supported pieces. Every new level adds an ability without removing earlier unlocks.
- **Stabilization** at Infusion Levels 5, 10, and 15 - First, Deep, and Harmonic Stabilization - performed at the Sculk Workbench.
- **Infusion Vessel**, a reusable item storing up to **3,000 Stored Infusion**, earned through Deep Dark gameplay.
- **Deep Link, Sculk Relay, and Deep Synchrony**, full-set progression at Levels 5, 10, and 15.
- **Four additional enchantments:** Deep Current, Seismic Thread, Pressure Sense, and Echo Streak, bringing the total to nine.
- Advancement goals for perfecting each equipment path.
- Extended Sculk Workbench progression, Deep Dark integration, and migration support for existing Sculk-Infused gear.

### Notes

- Progression preserves item identity, custom names, enchantments, and durability.
- Developed for multiplayer-compatible, client/server gameplay.

## 1.0.2 - Equipment Tooltip and Warden Ring Enchantment Fixes

- Fixed the armor tooltip incorrectly mentioning **Pillagers** instead of **Piglins**.
- Corrected Warden Ring enchantment restrictions. The ring **can no longer be enchanted** through Enchanting Infuser, anvils, enchanted books, or other enchantment systems.
- No balance changes.

## 1.0.1 - Metadata and Localization Fixes

- Corrected project metadata.
- Improved English localization consistency.
- Updated creator credits and project information.
- No gameplay or balance changes from 1.0.0.

## 1.0.0 - Initial Release

- Added Sculk-Infused Netherite armor, tools, and weapons.
- Added the Sculk Workbench and its custom crafting system.
- Added five custom Deep Dark-themed enchantments.
- Added Warden Ring and Sculk-Infused Golden Apple.
- Added Sonic Aegis, Cracked Sonic Aegis, Quieting Sigil, and Vibration Decoy.
- Added a dedicated advancement progression tree.
- Added Ancient City and Deeper and Darker Ancient Temple loot integration.
- Added JEI and Enchanting Infuser integration.
- Added custom particles, sounds, textures, and tooltips.
