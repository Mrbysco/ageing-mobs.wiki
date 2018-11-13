## Adding Biome Type Based Based Ageing
Biome Type based ageing is used to age a mob based on the type of biome it is standing in.

The String ```biomeType``` defines the biome type.
If for instance you want a mob to age if it's in a hot biome you'd use ```"HOT"```.

A list of Biomes Types that can be used: 
```"forest"```
```"wasteland"```
```"cold"```
```"dead"```
```"hot"```
```"mountain"```
```"coniferous"```
```"mesa"```
```"savanna"```
```"rare"```
```"plains"```
```"end"```
```"mushroom"```
```"snowy"```
```"nether"```
```"void"```
```"wet"```
```"dry"```
```"swamp"```
```"lush"```
```"water"```
```"dense"```
```"spooky"```
```"magical"```
```"ocean"```
```"sparse"```
```"beach"```
```"sandy"```
```"hills"```
```"river"```
```"jungle"```

You can use the String Array version if you want to specify multiple biome types.

**addBiomeTypeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String biomeType, int AgeingTime```**);**

**addBiomeTypeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String biomeType, int AgeingTime```**);**

```Added in 1.0.2```

**addBiomeTypeAgeing(**```String uniqueName, IEntityDefinition originalEntity, String originalNBTTags, IEntityDefinition agedEntity, String agedNBTTags, String[] biomeTypeArray, int AgeingTime```**);**

**addBiomeTypeAgeing(**```String uniqueName, String originalEntity, String originalNBTTags, String agedEntity, String agedNBTTags, int minTime, String[] biomeTypeArray, int AgeingTime```**);**