## Adding Light Level Based Based Ageing
Light Level based ageing is used to age a mob based light level of the spot the mob is standing in.

```minLevel``` and ```maxLevel```'s values correlate to the light level.
If lets say you only want mobs to age between light level 0 and 8 you would use ```0, 8```.

The boolean ```alone``` defines if the mob only ages if alone in that darkness. 
If you want it to age if the mob is alone use ```true``` else use ```false```.

The boolean ```reversable``` defines if the ageing is reversable if the mob is no longer within the specified light levels. 
If you want it reverse if back in light use ```true``` else use ```false```.

addLightLevelAgeing(```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int minLevel, int maxLevel, boolean alone, boolean reversable, int AgeingTime```);

addLightLevelAgeing(```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int minLevel, int maxLevel, boolean alone, boolean reversable, int AgeingTime```);

## Game Stages versions

Since 1.1 there is now support for requiring a stage from Gamestages using one of the following methods:

The String gamestage refers to the name of the stage you want it to require.

addStagedLightLevelAgeing(```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int minLevel, int maxLevel, boolean alone, boolean reversable, int AgeingTime```);

addStagedLightLevelAgeing(```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int minLevel, int maxLevel, boolean alone, boolean reversable, int AgeingTime```);
