## Adding Height Based Based Ageing
Height based ageing is used to age a mob based it's y level in the world.

Liquid based ageing has been introduced in version 1.1

```minHeight``` and ```maxHeight```'s values correlate to the y level.
If lets say you only want mobs to age between y level 0 and 60 you would use ```0, 60```.

addHeightAgeing(```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int minHeight, int maxHeight, int AgeingTime```);

addHeightAgeing(```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int minHeight, int maxHeight, int AgeingTime```);

## Game Stages versions

Since 1.1 there is now support for requiring a stage from Gamestages using one of the following methods:

The String gamestage refers to the name of the stage you want it to require.

addStagedHeightAgeing(```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int minHeight, int maxHeight, int AgeingTime```);

addStagedHeightAgeing(```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int minHeight, int maxHeight, int AgeingTime```);