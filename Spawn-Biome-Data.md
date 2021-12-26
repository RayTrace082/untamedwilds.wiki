## Description

Spawn Biome Data is the List of .json conditions that need to be fulfilled for a variant to spawn, while only one condition needs to pass to allow the variant to be chosen, each and every subcondition within that condition need to succeed. These conditions are given as a double List of Strings.

## Syntax

The system supports checking against internal Biome names, including biomes from other mods (prefix: 'resource'), the [Forge Biome Dictionary categories](https://github.com/MinecraftForge/MinecraftForge/blob/1.16.x/src/main/java/net/minecraftforge/common/BiomeDictionary.java) (prefix: 'dictionary'), and Vanilla Biome Categories, with valid categories being `taiga`, `extreme_hills`, `jungle`, `mesa`, `plains`, `savanna`, `icy`, `the_end`, `beach`, `forest`, `ocean`, `desert`, `river`, `swamp`, `mushroom` and `nether` (prefix: 'category'), additionally, the given condition may be inverted by starting the string with a '!'. 

## Examples

`"spawnBiomes":[ ["resource|minecraft:deep_cold_ocean"], ["resource|minecraft:frozen_ocean"], ["resource|minecraft:deep_frozen_ocean"] ]`

If the biome is a Deep Cold Ocean, Frozen Ocean or Deep Frozen Ocean, this is a valid variant

`"spawnBiomes":[ ["category|ocean", "!resource|minecraft:cold_ocean", "!resource|minecraft:frozen_ocean", "!resource|minecraft:deep_cold_ocean", "!resource|minecraft:deep_frozen_ocean"] ]`

If the biome is any Ocean (Vanilla category) AND isn't any of the stated biomes, this is a valid variant

`"spawnBiomes":[ ["category|taiga", "!resource|mega_taiga"], ["category|extreme_hills"] ]`

If the biome belongs to the Taiga Category AND is not a Mega Taiga, OR if the Biome belongs to the Extreme Hills category, this is a valid variant
