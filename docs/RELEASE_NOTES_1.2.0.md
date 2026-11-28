# Sculk-Infused Netherite v1.2.0 - QA HAUL Update

**Four builds. Two Minecraft versions. Two mod loaders. One Deep Dark progression system.**

Version 1.2.0 expands the mod beyond its original NeoForge build with Fabric support for 1.21.1 and Fabric/NeoForge support for Minecraft 26.2. It also improves the in-game guide, recipe viewers, user interfaces, and numerous gameplay interactions.

> The Infusion System, 15 progression levels, and 135 abilities were introduced in **v1.1.0**. Version **v1.2.0** expands compatibility and improves the experience around those mechanics.

## Supported downloads

| Minecraft | Loader | Expected release JAR filename |
| --- | --- | --- |
| 1.21.1 | Fabric | `sculkinfused_netherite-1.21.1-fabric-1.2.0.jar` |
| 1.21.1 | NeoForge | `sculkinfused_netherite-1.21.1-neoforge-1.2.0.jar` |
| 26.2 | Fabric | `sculkinfused_netherite-26.2-fabric-1.2.0.jar` |
| 26.2 | NeoForge | `sculkinfused_netherite-26.2-neoforge-1.2.0.jar` |

**Never upload `-dev.jar` files.** Confirm exact filename, file hash, Minecraft version, loader, and required dependencies before publishing each asset. Release binaries should be identical to the approved, tested artifacts.

## Highlights

- **Four supported platforms:** 1.21.1 and 26.2 on Fabric and NeoForge.
- **Reworked in-game guidance:** expanded Sculk Guide content, recipe illustrations, and clearer ability management.
- **Recipe integration:** improved Sculk Workbench and Stabilization views in JEI, plus REI on 1.21.1.
- **Fixes across the progression loop:** correct equipment shown in Stabilization previews and properly represented Infusion Vessel charges.
- **Utility-item improvements:** Sonic Aegis, Quieting Sigil, and Infusion Vessel interactions.
- **Minecraft 26.2 changes:** self-contained Deep Dark crafting materials, updated template recipes, and platform-specific accessory support.
- **Visual consistency:** improved advancement backgrounds and equipment rendering.

## Installation and required mods

| Minecraft | Loader | Required companion mods |
| --- | --- | --- |
| 1.21.1 | Fabric | Fabric API, Advanced Netherite (Fabric), Accessories, Deeper and Darker |
| 1.21.1 | NeoForge | Advanced Netherite (NeoForge), Accessories, Deeper and Darker |
| 26.2 | Fabric | Fabric API, Advanced Netherite (Fabric), Trinkets Updated |
| 26.2 | NeoForge | Advanced Netherite (NeoForge), Curios |

Use **Java 21** for Minecraft 1.21.1 and **Java 25** for Minecraft 26.2 according to the release preparation matrix. See [installation instructions](INSTALLATION.md).

**Optional integrations:** JEI across all four builds; REI on the 1.21.1 builds. Install the same required mods on both client and server.

## Sonic Aegis reminder

Hold a Sonic Aegis in the offhand to absorb one **Warden sonic boom**. The absorbed attack turns it into a **Cracked Sonic Aegis**. Combine the cracked item with an **Echo Shard** at the **Sculk Workbench** to restore it. The cracked state is not obtained through a separate crafting recipe.

## Credits and modpack permission

Created by **JustCax** and **BlackCatGirl_08**. Textures by **BlackCatGirl_08**. Unmodified official releases are permitted in modpacks subject to the [LICENSE](../LICENSE). This is an unofficial addon, not endorsed by Mojang, Microsoft, or companion-mod authors.

---

**Publication note:** This document is a GitHub Release-body draft. Do not create a `v1.2.0` tag on the existing legacy source tree, or attach unverified JARs. Publish the tag only once the corresponding source state and release assets have been approved. GitHub's released binaries should match the tested CurseForge artifacts.
