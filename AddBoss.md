## Adding Boss Ageing
Boss ageing is used when the aged mob is a boss mob. 
Using ```maxInArea``` the mob can only age if the amount of boss mobs that are in the area are less than the specified number. 
If you use ```0``` it allows infinite boss mobs. (I don't know why you'd do that. If you use 0 you might as well use Regular Ageing.)

The checkRange specifies the range to check for the boss mob. For instance if you use ```10``` it will check 10 in every direction.

**addBossAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int maxInArea, int checkRange, int AgeingTime```**);**

**addBossAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int maxInArea, int checkRange, int AgeingTime```**);**

## Game Stages versions

Since 1.1 there is now support for requiring a stage from Gamestages using one of the following methods:

The String gamestage refers to the name of the stage you want it to require.

**addStagedBossAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int maxInArea, int checkRange, int AgeingTime```**);**

**addStagedBossAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int maxInArea, int checkRange, int AgeingTime```**);**