## Adding Nearby Entity based Ageing
Nearby Entity based ageing is used when a mob requires a specific entity to be nearby in order for it to age.

Nearby Entity based ageing has been introduced in version 1.1

**addNearbyEntityAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String nearbyEntity, String nearbyEntityData, int radius, int AgeingTime```**);**

**addNearbyEntityAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, String nearbyEntity, IEntityDefinition nearbyEntityData, int radius, int AgeingTime```**);**

## Game Stages versions

Since 1.1 there is now support for requiring a stage from Gamestages using one of the following methods:

The String gamestage refers to the name of the stage you want it to require.

**addStagedNearbyEntityAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String nearbyEntity, String nearbyEntityData, int radius, int AgeingTime```**);**

**addStagedNearbyEntityAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, String nearbyEntity, IEntityDefinition nearbyEntityData, int radius, int AgeingTime```**);**