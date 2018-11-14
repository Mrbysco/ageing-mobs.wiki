## Adding Regular Ageing
Regular ageing is used when a mob doesn't require any specific factors.

**addRegularAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int AgeingTime```**);**

**addRegularAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int AgeingTime```**);**

## Game Stages versions

Since 1.1 there is now support for requiring a stage from Gamestages using one of the following methods:

The String gamestage refers to the name of the stage you want it to require.

**addStagedRegularAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int AgeingTime```**);**

**addStagedRegularAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int AgeingTime```**);**