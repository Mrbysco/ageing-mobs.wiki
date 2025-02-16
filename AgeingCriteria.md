# AgeingCriteria
An AgeingCriteria Object consists of a list ageing information.

##  Importing the package
To properly use the Object you should import the package using the following import: <br />
```import mods.ageingmobs.AgeingCriteria;```

## Constructing AgeingCriteria
To construct an AgeingCriteria Object you have to insert the following parameters <br />```AgeingData ageingData```<br /> 
<br />
An example would be the following: <br />
`var llamaCriteria = new AgeingCriteria(LlamaToRavagerAgeing);` <br />
Once it's constructed you can use the functions to transform it into whatever you need.

## Functions
To set the type of the AgeingCriteria Object you can use the following functions: <br />
For Biome based: ``constructBiome(MCBiome biome)`` or ``constructBiome(String biomeName)`` (BiomeName needs to be the biome registry name for example ``"minecraft:desert"``) <br />
Biome based ageing is used to age a mob based on the biome it is standing in.<br />
<br />
For Biome Type based: ``constructBiomeType(String biomeType)`` (For a list of possible Biome Types check below the page) <br />
Biome Type based ageing is used to age a mob based on the type of biome it is standing in. <br/>
A list of Biomes Types that can be used: 
```"forest"``` ```"wasteland"``` ```"cold"``` ```"dead"``` ```"hot"``` ```"mountain"``` ```"coniferous"``` ```"mesa"``` ```"savanna"``` ```"rare"``` ```"plains"``` ```"end"``` ```"mushroom"``` ```"snowy"``` ```"nether"``` ```"void"``` ```"wet"``` ```"dry"``` ```"swamp"``` ```"lush"``` ```"water"``` ```"dense"``` ```"spooky"``` ```"magical"``` ```"ocean"``` ```"sparse"``` ```"beach"``` ```"sandy"``` ```"hills"``` ```"river"``` ```"jungle"``` <br />
<br/>
For Block based: ``constructBlockBased(MCBlock[] blocks, Boolean nearBlock, int radius)`` or ``constructBlockBased(String[] blockNames, Boolean nearBlock, int radius)`` (blockNames need to be the registry name of the blocks) <br />
<br/>
For Boss based: ``constructBoss(int maxInArea, int checkRadius)``<br />
Using ```maxInArea``` the mob can only age if the amount of boss mobs that are in the area are less than the specified number. <br />
The ``checkRadius`` specifies the radius to check for the boss mob. For instance if you use ```10``` it will check 10 in every direction. <br />
<br/>
For Dimension based: ``constructDimension(Integer[] dimensions)`` (``dimensions`` is an array of dimension ID's)<br />
<br/>
For Entity based: ``constructEntity(MCEntityType nearbyEntity, String nearbyEntityData, int radius)``<br />
<br/>
For Height based: ``constructHeight(int minHeight, int maxHeight)``<br />
```minHeight``` and ```maxHeight```'s values correlate to the y level.<br />
If lets say you only want mobs to age between y level 0 and 60 you would use ```0, 60```.<br />
<br/>
For Light based: ``constructLight(int lightLevelMin, int lightLevelMax, boolean aloneBased, boolean reversible)``<br />
<br/>
For Liquid based: ``constructLiquidBased(String liquidName, Boolean reversible)`` (liquidName needs to be the liquid's registry name for example ``"minecraft:water"``)<br />
<br/>
For Magic based: ``constructMagic(int range)`` (Magic blocks can be added through the config)<br />
<br/>
For Moon based: ``constructMoon(String moonPhase)`` (For a list of possible Moon Phase names check below the page)<br />
<br />
Possible moon phases (in chronological order as they appear in-game) : ```"Full Moon"```, ```"Waning Gibbous"```, ```"Last Quarter"```, ```"Waning Crescent"```, ```"New Moon"```, ```"Waxing Crescent"```, ```"First Quarter"``` and ```"Waxing Gibbous"```.
<br/>
For Time based: ``constructTime(int minTime, int maxTime)``<br />
<br/>
**The following 2 exist in 4.1.0 (1.20.1) and 6.1.0 (1.21) and above:**

For Effect based: ``constructEffect(MobEffect effect)``<br />
<br/>
For checking if the mob is in a village: ``constructVillage()``<br />
<br/>

## Registering
To register the AgeingData object you can should import the ``ChangeAgeing`` package using: <br />
``import mods.ageingmobs.ChangeAgeing;`` <br />
An example would be: <br />
``ChangeAgeing.addAgeing(LlamaToRavagerAgeing);`` (Which would register the example above) <br />

## Extra information
An example of an ``MCEntityType`` Object would be ``<entitytype:pig>``. <br />
<br />
The NBTTags String can be used to specify specific NBT tags to look for / to give to the aged entity when it transforms into that entity. The NBTTags String can be kept empty if not needed using "". <br />