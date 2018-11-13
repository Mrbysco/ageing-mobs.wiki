## Import
```Import mods.ageingmobs;```

## Basic information
The String uniqueName should be kept unique. 
If you want a mob to have multiple ageing factors that result into the same outcome use the same uniqueName.

The entity can be specified using either IEntityDefinition or it's name using the String variant.
An example of IEntityDefinition is: ```<entity:minecraft:pig>```.
An example of using the entities name using a String is: ```"minecraft:pig"```.

The NBTTags String can be used to specify specific NBT tags to look for / to give to the aged entity when it transforms into that entity. 
The NBTTags String can be kept empty if not needed using ```""```.

AgeingTime is the time in seconds that it takes for the originalEntity to age into the agedEntity.


Each different section is now it's own page.