## Adding Biome Based Based Ageing
Biome based ageing is used to age a mob based on the biome it is standing in.

The String ```biome``` defines the biome.
If for instance you want a mob to age if it's in a Mushroom island biome you'd use ```"minecraft:mushroom_island"```.

A list of Biomes can be generated through CraftTweaker's own ```/ct biomes``` command.

You can use the String/IBiome Array versions if you want to specify multiple biomes.

**addBiomeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String biome, int AgeingTime```**);**

**addBiomeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String biome, int AgeingTime```**);**

**addBiomeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, IBiome biome, int AgeingTime```**);**

**addBiomeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, IBiome biome, int AgeingTime```**);**

## Array versions

**addBiomeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] biomeArray, int AgeingTime```**);**

**addBiomeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String[] biomeArray, int AgeingTime```**);**

**addBiomeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, IBiome[] biomeArray, int AgeingTime```**);**

**addBiomeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, IBiome[] biomeArray, int AgeingTime```**);**
