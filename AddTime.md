## Adding Time Based Based Ageing
Time based ageing is used to age a mob based on the world time.
```minTime``` and ```maxTime```'s values correlate to the world time.
If lets say you only want mobs to age between 0 and 2000 world time you would use ```0, 2000```.

**addTimeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, int minTime, int maxTime, int AgeingTime```**);**

**addTimeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, int maxTime, int AgeingTime```**);**