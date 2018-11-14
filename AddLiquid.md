## Adding Liquid Based Based Ageing
Liquid based ageing is used to age a mob based on liquid it's standing in.

Liquid based ageing has been introduced in version 1.1

If you want it to age based on the blocks nearby use ```**addLiquidNearbyAgeing```.

The liquid can be specified using either ILiquidStack or the fluids name using the String variant.
Some examples of ILiquidStacks are: ```<liquid:lava>``` or ```<fluid:lava>```.
An example of the liquids name using a String is: ```"lava"```.

A list of registered liquids can be generated through CraftTweaker's own ```/ct liquids``` command.

You can use the String/ILiquidStack Array versions if you want to specify multiple liquids.

**addLiquidAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String liquid, int AgeingTime```**);**

**addLiquidAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String liquid, int AgeingTime```**);**

**addLiquidAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, ILiquidStack liquid, int AgeingTime```**);**

**addLiquidAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, ILiquidStack liquid, int AgeingTime```**);**

## Array versions

**addLiquidAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] liquid, int AgeingTime```**);**

**addLiquidAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String liquid[], int AgeingTime```**);**

**addLiquidAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, ILiquidStack liquid[], int AgeingTime```**);**

**addLiquidAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, ILiquidStack liquid[], int AgeingTime```**);**

## Game Stages versions

Since 1.1 there is now support for requiring a stage from Gamestages using one of the following methods:

The String gamestage refers to the name of the stage you want it to require.

**addStagedLiquidAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String liquid, int AgeingTime```**);**

**addStagedLiquidAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String liquid, int AgeingTime```**);**

**addStagedLiquidAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, ILiquidStack liquid, int AgeingTime```**);**

**addStagedLiquidAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, ILiquidStack liquid, int AgeingTime```**);**

## Game Stages Array versions

**addStagedLiquidAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] liquid, int AgeingTime```**);**

**addStagedLiquidAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String liquid[], int AgeingTime```**);**

**addStagedLiquidAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, ILiquidStack liquid[], int AgeingTime```**);**

**addStagedLiquidAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, ILiquidStack liquid[], int AgeingTime```**);**