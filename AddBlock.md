## Adding Block Based Based Ageing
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
