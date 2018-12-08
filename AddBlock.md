## Adding Block Based Based Ageing
Block based ageing is used to age a mob based on block it's standing on or are nearby.

If you want a mob to age based on the block it's standing on use ```**addBlockAgeing```.
If you want it to age based on the blocks nearby use ```**addBlockNearbyAgeing```.

With ```**addBlockNearbyAgeing``` comes the ```radius``` variable. This specifies the radius around the mob in which it checks for blocks.

You can use the String Array version if you want to specify multiple blocks.

**addBlockAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String block, int AgeingTime```**);**

**addBlockAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String block, int AgeingTime```**);**

**addBlockNearbyAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String block, int radius, int AgeingTime```**);**

**addBlockNearbyAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, String block, int radius, int AgeingTime```**);**

## Array versions

**addBlockAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] blockArray, int AgeingTime```**);**

**addBlockAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String[] blockArray, int AgeingTime```**);**

**addBlockNearbyAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] blockArray, int radius, int AgeingTime```**);**

**addBlockNearbyAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, String[] blockArray, int radius, int AgeingTime```**);**

## Game Stages versions

Since 1.1 there is now support for requiring a stage from Gamestages using one of the following methods:

The String gamestage refers to the name of the stage you want it to require.

**addStagedBlockAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String block, int AgeingTime```**);**

**addStagedBlockAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String block, int AgeingTime```**);**

**addStagedBlockNearbyAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String block, int AgeingTime```**);**

**addStagedBlockNearbyAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String block, int AgeingTime```**);**

## Game Stages Array versions

**addStagedBlockAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] blockArray, int AgeingTime```**);**

**addStagedBlockAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String[] blockArray, int AgeingTime```**);**

**addStagedBlockNearbyAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] blockArray, int AgeingTime```**);**

**addStagedBlockNearbyAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String[] blockArray, int AgeingTime```**);**