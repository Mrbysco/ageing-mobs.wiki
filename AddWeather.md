## Adding Weather Based Ageing
Time based ageing is used to age a mob based on weather.
The String ```weather``` can be used to age a mob if the weather matches the specified weather.

Possible weather: ```"clear"```, ```"rain"``` and ```"thunder"```
```"rain"``` means only when raining and not when thundering. For both use ```"rain;thunder"```.

**addWeatherAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String weather, int AgeingTime```**);**

**addWeatherAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, String weather, int AgeingTime```**);**
