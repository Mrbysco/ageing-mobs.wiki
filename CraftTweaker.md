## Import
```Import mods.ageingmobs;```

## Basic information
The String uniqueName should be kept unique. 
If you want a mob to have multiple ageing factors that result into the same outcome use the same uniqueName.

The entity can be specified using either IEntityDefinition or it's name using the String variant.
An example of IEntityDefinition is: ```<entity:minecraft:pig>```.
An example of using the entities name using a String is: ```"minecraft:pig"```.

The NBTTags String can be used to specify specific NBT tags to look for / to give to the aged entity when it transforms into that entity. 
The NBTTags String can be kept empty if not needed using ```""```.

AgeingTime is the time in seconds that it takes for the originalEntity to age into the agedEntity.

## adding Regular Ageing
Regular ageing is used when a mob doesn't require any specific factors.

**addRegularAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int AgeingTime```**);**

**addRegularAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int AgeingTime```**);**

## adding Boss Ageing
Boss ageing is used when the aged mob is a boss mob. 
Using ```maxInArea``` the mob can only age if the amount of boss mobs that are in the area are less than the specified number. 
If you use ```0``` it allows infinite boss mobs. (I don't know why you'd do that. If you use 0 you might as well use Regular Ageing.)

The checkRange specifies the range to check for the boss mob. For instance if you use ```10``` it will check 10 in every direction.

**addBossAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int maxInArea, int checkRange, int AgeingTime```**);**

**addBossAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int maxInArea, int checkRange, int AgeingTime```**);**

## adding Weather Based Ageing
Time based ageing is used to age a mob based on weather.
The String ```weather``` can be used to age a mob if the weather matches the specified weather.

Possible weather: ```"clear"```, ```"rain"``` and ```"thunder"```
```"rain"``` means only when raining and not when thundering. For both use ```"rain;thunder"```.

**addBossAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String weather, int AgeingTime```**);**

**addBossAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, String weather, int AgeingTime```**);**

## adding Time Based Based Ageing
Time based ageing is used to age a mob based on the world time.
```minTime``` and ```maxTime```'s values correlate to the world time.
If lets say you only want mobs to age between 0 and 2000 world time you would use ```0, 2000```.

**addTimeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int minTime, int maxTime, int AgeingTime```**);**

**addTimeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int maxTime, int AgeingTime```**);**

## adding Light Level Based Based Ageing
Light Level based ageing is used to age a mob based light level of the spot the mob is standing in.
```minLevel``` and ```maxLevel```'s values correlate to the light level.
If lets say you only want mobs to age between light level 0 and 8 you would use ```0, 8```.

The boolean ```alone``` defines if the mob only ages if alone in that darkness. 
If you want it to age if the mob is alone use ```true``` else use ```false```.

The boolean ```reversable``` defines if the ageing is reversable if the mob is no longer within the specified light levels. 
If you want it reverse if back in light use ```true``` else use ```false```.

**addLightLevelAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int minLevel, int maxLevel, boolean alone, boolean reversable, int AgeingTime```**);**

**addLightLevelAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int minLevel, int maxLevel, boolean alone, boolean reversable, int AgeingTime```**);**

## adding Biome Based Based Ageing
Biome based ageing is used to age a mob based on the biome it is standing in.

The String ```biome``` defines the biome.
If for instance you want a mob to age if it's in a Mushroom island biome you'd use ```"minecraft:mushroom_island"```.

A list of Biomes can be generated through CraftTweaker's own ```/ct biomes``` command.

You can use the String Array version if you want to specify multiple biomes.

**addBiomeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String biome, int AgeingTime```**);**

**addBiomeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String biome, int AgeingTime```**);**

**addBiomeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] biomeArray, int AgeingTime```**);**

**addBiomeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String[] biomeArray, int AgeingTime```**);**

**addBiomeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, IBiome biome, int AgeingTime```**);**

**addBiomeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, IBiome biome, int AgeingTime```**);**

## adding Biome Type Based Based Ageing
Biome Type based ageing is used to age a mob based on the type of biome it is standing in.

The String ```biomeType``` defines the biome type.
If for instance you want a mob to age if it's in a hot biome you'd use ```"HOT"```.

A list of Biomes Types that can be used: ```"HOT"```, ```"COOL"```, ```"ICY"``` and ```"DESERT"```.

**addBiomeTypeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String biomeType, int AgeingTime```**);**

**addBiomeTypeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String biomeType, int AgeingTime```**);**

## adding Block Based Based Ageing
Block based ageing is used to age a mob based on block it's standing on or are nearby.

If you want a mob to age based on the block it's standing on use ```**addBlockAgeing```.
If you want it to age based on the blocks nearby use ```**addBlockNearbyAgeing```.

With ```**addBlockNearbyAgeing``` comes the ```radius``` variable. This specifies the radius around the mob in which it checks for blocks.

You can use the String Array version if you want to specify multiple blocks.

**addBlockAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String block, int AgeingTime```**);**

**addBlockAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String block, int AgeingTime```**);**

**addBlockNearbyAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String block, int AgeingTime```**);**

**addBlockNearbyAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String block, int AgeingTime```**);**

**addBlockAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] blockArray, int AgeingTime```**);**

**addBlockAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String[] blockArray, int AgeingTime```**);**

**addBlockNearbyAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] blockArray, int AgeingTime```**);**

**addBlockNearbyAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String[] blockArray, int AgeingTime```**);**

## adding Dimension Based Based Ageing
Dimension based ageing is used to age a mob based on the type of dimension it is in.

The ```dimension``` integer defines the dimension id.

You can use the integer Array version if you want to specify multiple dimensions.

**addBiomeTypeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int dimension, int AgeingTime```**);**

**addBiomeTypeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int dimension, int AgeingTime```**);**You can use the integer Array version if you want to specify multiple dimensions.

**addBiomeTypeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int[] dimensionArray, int AgeingTime```**);**

**addBiomeTypeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int[] dimensionArray, int AgeingTime```**);**

## adding Moon Based Ageing
Moon based ageing is used to age a mob based on the moon phase.
The String ```moonPhase``` can be used to age a mob if the moon phase matches the specified phase.

Possible phases (in chronological order as they appear in-game) : ```"Full Moon"```, ```"Waning Gibbous"```, ```"Last Quarter"```, ```"Waning Crescent"```, ```"New Moon"```, ```"Waxing Crescent"```, ```"First Quarter"``` and ```"Waxing Gibbous"```.

If you do not know what the moon phases look like you can check them out on the [Minecraft Wiki #Moon Phases](https://minecraft.gamepedia.com/Moon#Phases)

You can use the String Array version if you want to specify multiple moon phases.

**AddMoonPhaseAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String moonPhase, int AgeingTime```**);**

**AddMoonPhaseAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, String moonPhase, int AgeingTime```**);**

**AddMoonPhaseAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] moonPhase, int AgeingTime```**);**

**AddMoonPhaseAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, String[] moonPhase, int AgeingTime```**);**

## adding Magic Based Ageing
Magic based ageing is used to age a mob based on the amount of magical blocks nearby.

If you want to add new magic blocks to the list head over to the section on it in [Config](Config)

**AddMagicAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int AgeingTime```**);**

**AddMagicAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int AgeingTime```**);**
