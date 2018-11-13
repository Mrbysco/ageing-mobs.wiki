## Config Name
```
ageingmobs.cfg
```

## General Settings

In the general section of the config you can enable/disable mob ageing that come with the mod.
Some of the sections even have extra options so you can change stuff like the radius and max amount of bosses it checks for.

## List Settings

###Dimensions with a moon:
Dimensions that the mod recognizes having a moon. By default only has the overworld.
To add new dimensions just add new lines. Seperate each dimension id with a new line.
Example (added ```7``` and ```1337``` in the example):
```
S:"Dimensions with a moon" <
            0
			7
			1337
         >
```



###Magical Block List:
Blocks that are seen as magical, by removing the blocks they won't be seen as magical by the mod. syntax: modid:block;effectiveness
To add new blocks just add new lines. Seperate each dimension block with a new line.
Example (I've added ```minecraft:mycelium``` with effectiveness of ```0.2``` in the example):
```
S:"Magical Block List" <
	minecraft:bookshelf;0.2
	minecraft:brewing_stand;0.5
	minecraft:enchanting_table;1
	minecraft:mycelium;0.2
 >
```

