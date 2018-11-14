## Adding Dimension Based Based Ageing
Dimension based ageing is used to age a mob based on the type of dimension it is in.

The ```dimension``` integer defines the dimension id.

You can use the integer Array version if you want to specify multiple dimensions.

**addDimensionAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int dimension, int AgeingTime```**);**

**addDimensionAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int dimension, int AgeingTime```**);**You can use the integer Array version if you want to specify multiple dimensions.

## Array versions

**addDimensionAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int[] dimensionArray, int AgeingTime```**);**

**addDimensionAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int[] dimensionArray, int AgeingTime```**);**

## Game Stages versions

Since 1.1 there is now support for requiring a stage from Gamestages using one of the following methods:

The String gamestage refers to the name of the stage you want it to require.

**addStagedDimensionAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int dimension, int AgeingTime```**);**

**addStagedDimensionAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int dimension, int AgeingTime```**);**You can use the integer Array version if you want to specify multiple dimensions.

## Game Stages Array versions

**addStagedDimensionAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int[] dimensionArray, int AgeingTime```**);**

**addStagedDimensionAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int[] dimensionArray, int AgeingTime```**);**