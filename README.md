# Death's Unpackables

**A Minecraft Java Edition datapack focused on inventory management, material compression and reversible crafting.**

## About

Minecraft allows many resources to be compressed into blocks, but not all of those blocks can be converted back into their original ingredients. Additionally, accidentally crafting the wrong building blocks can result in an unnecessary loss of resources.

**Death's Unpackables** aims to address these problems by expanding Minecraft's crafting system with reverse crafting recipes.

Originally developed for use on a multiplayer survival server, the datapack has been developed, refined and tested through more than three years of practical use. Its goal is to improve the existing survival experience without requiring players to change how they play the game.

## Features

### Unpackables

Blocks made from a single material can be converted back into their constituent resources where a suitable reverse recipe can be defined. This allows more blocks to function as compact storage for bulk materials, reducing the amount of inventory and storage space required.

For example, a block of quartz can be converted back into four nether quartz, making quartz blocks a practical storage option rather than a one-way crafting conversion.

Some reverse recipes also apply to naturally generated blocks. These additional resource conversions are an intentional part of the datapack; players are free to choose whether to use them.

>**Unpacking items can be done by either placing the item in question into the crafting grid, or can be done in large amounts by using the recipe book.**

### Crafting Recovery

Additional reverse crafting recipes allow players to recover materials from accidentally crafted blocks and items.

Where multiple vanilla crafting methods exist, reverse recipes are designed around the most efficient applicable crafting route to avoid introducing resource duplication exploits. As a result, some recipes may return fewer materials than were originally used at a crafting table.

The aim is to recover resources wherever possible, rather than punish players for a simple crafting mistake.

>**Uncrafting items can be done by either placing the item in question into the crafting grid, or can be done in large amounts by using the recipe book.**

### Stonecutter Expanded Recipes

Additional crafting recipes for certain blocks are now available in the stonecutter. It will be more resource efficient to use these recipes, which maintains parity with other pre-existing recipes. 

>**Place the item into the stonecutter, then select the variant you want to create.**

## Recipe Guidelines

When new blocks are added to Minecraft, they will only qualify for this datapack if the following ruleset is followed.

| Rule | Description |
| --- | --- |
| Material Composition | Blocks crafted entirely from a single material should generally be eligible for unpacking. |
| Inventory Compression | Where possible, materials should be able to be compressed and decompressed for more efficient storage. |
| Crafting Recovery | Players should be able to recover materials from accidentally crafted blocks where practical. |
| Material Conservation | Reverse crafting must not return more material than the most efficient available method of crafting that item requires, including recipes introduced by the datapack. |
| Duplication Prevention | Recipes must be evaluated alongside existing vanilla and datapack recipes to ensure they do not introduce unintended resource duplication. 

## Vanilla Recipe Changes

In recent Minecraft updates, Mojang has started introducing crafting changes similar to those that have been part of this datapack for several years. 

When functionality provided by **Death's Unpackables** is introduced into vanilla Minecraft, the affected recipes will be reviewed on a case-by-case basis. Recipes that are made redundant or conflict with newly introduced vanilla functionality may be modified ore removed accordingly. 

The intention of this datapack is to complement vanilla Minecraft, not compete with it. Where vanilla Minecraft provides equivalent functionality, there is little reason for the datapack to maintain its own implementation. 

## Compatibility

- **Edition:** Minecraft Java Edition
- **Environment:** Singleplayer and multiplayer worlds

>**Supported Minecraft Versions:**
>- 26.1
>- 26.2 
>- 26.3

Each release will be tested prior to being released to the public. The goal here is to make the datapack load without errors. 

Snapshot versions will not be supported but new blocks introduced in them will be implemented within the development branch. 

## Installation

1. Download the datapack for your Minecraft version from the repository's Releases section.
2. Open your Minecraft world's `datapacks` folder. On a dedicated server, this is inside the active world folder.
3. Place the downloaded datapack ZIP file into the `datapacks` folder. Ensure that `pack.mcmeta` and the `data` folder are at the root of the ZIP archive.
4. Start the world or server, or run `/reload` if the world is already running and you have the necessary permissions.
5. Run `/datapack list enabled` to verify that the datapack is enabled.

Back up your world before installing or updating any datapack.

## Feedback and Contributions

Bug reports, suggestions and contributions are welcome.

If you encounter an incorrect crafting ratio, a potential duplication exploit or a compatibility issue, please open an issue on GitHub and include:

- Your Minecraft version.
- Your datapack version.
- The affected recipe or block.
- Steps to reproduce the issue.

## License

Death's Unpackables is open-source and licensed under the [MIT License](LICENSE).

## Credits

Created and maintained by [Deathdealer](https://www.youtube.com/@Deathdealer).

Death's Unpackables is an independent community project and is not affiliated with Mojang Studios or Microsoft.
