As of the versions X.5.X, some of the data associated to the various Species has been moved into .JSON files. These files can be found under `~data/untamedwilds/entities/`, and can be overriden through a datapack. Do note that there is currently no way to merge new data, only the whole file can be overriden 

Data is defined twice hierarchically, once as a fallback for every species, and a second time, under the `species` list with an entry for each defined species. Species data has priority over the default, if both are defined.

# Parameters
***

* `name` (string): Internal name of the species, should not include spaces, this value is used to reference other data (eg. lang entries and .JSON model files)

* `variant` (integer): Internal ID of the species, must be unique, and should be assigned sequentially

* `scale` (float): Defines the scale of each variant, relative to the original model's size

* `rarity` (integer): How rare the variant is, relative to each other. Variants are chosen from the sum of rarities of all valid variants for the spawn location

* `attack` (float): Defines the attack strength of the variant. Does nothing unless the Java class implements the INeedsPostUpdate interface

* `health` (float): Defines the maximum health of the variant. Does nothing unless the Java class implements the INeedsPostUpdate interface

* `activityType` (string): Defines the activity type, valid values are `diurnal`, `nocturnal`, `crepuscular`, `cathemeral`, `insomniac`

* `favourite_food` (string): Full path to the mob's favorite item (eg. `minecraft:wheat`), relevant for the purposes of taming and breeding (if enabled in the config). Supports items from other mods

* `growing_time` (integer): Defines how long in days it takes for a mob to breed and/or grow up. Growing up takes twice this value. You can further define how long each cycle lasts from the config file (24000 by default, a Minecraft day)

* `offspring` (integer): How many mobs are born or how many eggs are laid after each breeding

* `skins` (integer): Defines how many skins each mob has. This value is a two-digit number, where the first digit represents how many skins a mob has, and the second digit how many rare skins the mob has (eg. Green Arowana have 12, 1 normal skin, 2 rare skins). Skins matching the defined numbers should be present in the appropiate folder, suffixed with _n or _nr (where n is replaced with the number)

* `sounds` (Map<string, string>): Defines the sounds used by every variant in certain actions. Valid keys are `ambient`, `hurt`, `death` and `threat`, each of which points towards the sound's Resource Location. Do note that a few of the sound events cannot be edited in this manner (eg. Bear cub sounds)

* `flags` (Map<string, integer>): Additional data specific to each mob, keys should be enough to identify the purpose of the flag value. Do note that flags need to be interpreted in-code and will not work if the class file has not been setup to interpret it

* `spawnBiomes` (List<String>): List of Biome Categories where the variant can spawn. Valid categories are `taiga`, `extreme_hills`, `jungle`, `mesa`, `plains`, `savanna`, `icy`, `the_end`, `beach`, `forest`, `ocean`, `desert`, `river`, `swamp`, `mushroom` and `nether`. Do note that certain ocean mobs do use their own hardcoded approach, the goal is to eventually flexibilize this system to allow more granularity.



