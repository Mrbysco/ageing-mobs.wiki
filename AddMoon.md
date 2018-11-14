## Adding Moon Based Ageing
Moon based ageing is used to age a mob based on the moon phase.
The String ```moonPhase``` can be used to age a mob if the moon phase matches the specified phase.

Possible phases (in chronological order as they appear in-game) : ```"Full Moon"```, ```"Waning Gibbous"```, ```"Last Quarter"```, ```"Waning Crescent"```, ```"New Moon"```, ```"Waxing Crescent"```, ```"First Quarter"``` and ```"Waxing Gibbous"```.

If you do not know what the moon phases look like you can check them out on the [Minecraft Wiki #Moon Phases](https://minecraft.gamepedia.com/Moon#Phases)

You can use the String Array version if you want to specify multiple moon phases.

**addMoonPhaseAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String moonPhase, int AgeingTime```**);**

**addMoonPhaseAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, String moonPhase, int AgeingTime```**);**

## Array versions

**addMoonPhaseAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] moonPhase, int AgeingTime```**);**

**addMoonPhaseAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, String[] moonPhase, int AgeingTime```**);**

## Game Stages versions

Since 1.1 there is now support for requiring a stage from Gamestages using one of the following methods:

The String gamestage refers to the name of the stage you want it to require.


**addStagedMoonPhaseAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String moonPhase, int AgeingTime```**);**

**addStagedMoonPhaseAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, String moonPhase, int AgeingTime```**);**

## Game Stages Array versions

**addStagedMoonPhaseAgeing(**```String uniqueName, String gamestage, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] moonPhase, int AgeingTime```**);**

**addStagedMoonPhaseAgeing(**```String uniqueName, String gamestage, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, String[] moonPhase, int AgeingTime```**);**