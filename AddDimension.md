## Adding Dimension Based Based Ageing
Dimension based ageing is used to age a mob based on the type of dimension it is in.

The ```dimension``` integer defines the dimension id.

You can use the integer Array version if you want to specify multiple dimensions.

**addDimensionAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int dimension, int AgeingTime```**);**

**addDimensionAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int dimension, int AgeingTime```**);**You can use the integer Array version if you want to specify multiple dimensions.

## Array versions

**addDimensionAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int[] dimensionArray, int AgeingTime```**);**

**addDimensionAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int[] dimensionArray, int AgeingTime```**);**
