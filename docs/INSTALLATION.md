# Installation and Compatibility

Sculk-Infused Netherite is a companion addon for Advanced Netherite. You must select the correct **Minecraft version, mod loader, and companion-mod variants**.

## Supported v1.2.0 configurations

| Minecraft | Loader | Required mods | Java |
| --- | --- | --- | --- |
| 1.21.1 | Fabric | Fabric API, Advanced Netherite (Fabric), Accessories, Deeper and Darker | 21 |
| 1.21.1 | NeoForge | Advanced Netherite (NeoForge), Accessories, Deeper and Darker | 21 |
| 26.2 | Fabric | Fabric API, Advanced Netherite (Fabric), Trinkets Updated | 25 |
| 26.2 | NeoForge | Advanced Netherite (NeoForge), Curios | 25 |

**Different loaders are not interchangeable.** The Advanced Netherite Fabric and NeoForge distributions are separate. The 26.2 ports include their own Deep Dark crafting materials and do not require Deeper and Darker, according to the v1.2.0 release matrix.

## Installation steps

1. Select your target Minecraft version and loader.
2. Install the matching **Advanced Netherite** edition and every required companion mod in the table above.
3. Download the corresponding **Sculk-Infused Netherite v1.2.0** JAR from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/sculk-infused-netherite/files).
4. Install required dependencies and this mod into the instance's `mods` folder.
5. For multiplayer, install matching versions of required mods on the server and all connecting clients, subject to each dependency's deployment requirements.
6. Launch, check the mod list and logs for missing or incompatible dependencies, then use the in-game **Sculk Guide** to start progression.

## Optional recipe viewers

- **JEI:** optional, supported on all four v1.2.0 builds.
- **REI:** optional, supported on Minecraft 1.21.1 Fabric and NeoForge.
- **Enchanting Infuser:** existing NeoForge integration; check its compatible version before installation.

Do not install both loader variants of a mod into the same instance. Optional recipe viewers should be installed only where their own dependencies and loader support match the game.

## Modpack usage

The [project license](../LICENSE) permits unmodified official releases in modpacks obtained from official distribution sources. Rehosting the mod as a separate download, repackaging modified builds, and reusing original artwork require express permission.

For pack creators, verify all dependency relationships against the **specific CurseForge file** selected; file-level dependencies differ between the four ports. Back up existing worlds before upgrading a pack, and smoke-test both a new world and an existing save.

## Reporting problems

Open an [issue](https://github.com/JustCax/Sculk-Infused-Netherite/issues) including:

- Sculk-Infused Netherite release filename
- Minecraft version, loader, and Java version
- Exact dependency versions and relevant mod list
- Reproduction steps, expected behavior, and actual behavior
- Relevant `latest.log` or crash report, with private information removed

The [official wiki](https://sculkinfusednetherite.pages.dev/wiki/) provides additional progression information; check whether a page has been updated to v1.2.0 before relying on version-specific details.
