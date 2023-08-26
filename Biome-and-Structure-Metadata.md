This page details the standard to define metadata for biomes and strucutres that are needed to display them on (biome)-maps. It currently works for the online [Minecraft Datapack Map](https://map.jacobsjo.eu) and the [World Preview Mod](https://modrinth.com/mod/world-preview/). Other maps are welcome to use this standard.

Biomes
======

### Colors (and display names)
Create a file `data/c/worldgen/biome_colors.json` specifying the color of each biome as follows:

```json
{
  "minecraft:beach": {
    "r": 244,
    "g": 238,
    "b": 5
  },
  "minecraft:snowy_beach": {
    "r": 249,
    "g": 255,
    "b": 150,
    "name": "Snowy Beach" // Optional display name field, instead of using language files.
  }
  //...
}
```

Note that you can specify the color of any biome, including biomes not defined by your mod. The use of language files is recommended over the `name` field. 

### Tags
Some maps might additionally make use of biome tags to classify biomes. Please make sure your biomes are in the correct tags, see [Fabric contention tags](https://github.com/FabricMC/fabric/tree/8cafc1423557e2c32f925a899af026559e78ef6c/fabric-convention-tags-v1/src/generated/resources/data/c/tags/worldgen/biome) and [Forge tags](https://github.com/MinecraftForge/MinecraftForge/tree/1.20.x/src/generated/resources/data/forge/tags/worldgen/biome). Especially make sure to put cave biomes in `c:caves` and/or `forge:is_cave`


Structures
==========
Create a file `c/worldgen/structure_icons.json` specifying the icons. Icons can be either **vanilla** items or custom textures. When custom textures are used, a vanilla item should be specified as a fallback as not all maps are guaranteed to load textures from assets. 

### Icons (and display names)
```json
{
  "minecraft:ruined_portal_desert": {
    "texture": "world_preview:textures/structure/ruined_portal.png", // Optional use of a custom texture
    "item": "minecraft:obsidian" // Vanilla item to use as icon, used as fallback if a texture is specified.
    "name": "Desert Ruined Portal" // Optional display name field, instead of using language files.
  },
  "minecraft:stronghold": //...
  //...
}
```

Note that you can specify the color of any structure, including structures not defined by your mod. The use of language files is recommended over the `name` field. 

### Tags
Maps might give the user a menu to enable and disable structures. To control this behavior, use the following 2 `worldgen/structure` tags:
- `c:display_on_map_by_default`: Specifies structures that should be enabled by default, without manual selection by the user. The user might still be able to disable the structures.
- `c:hide_on_map`: Specifies structures that should never be shown on a map. These structures will not show up in the list of structures to enable. If you have technical/internal structures that aren't visible in survival gameplay, you should add them to this tag. You do not need to specify icons for these structures.
