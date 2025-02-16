# AgeingData
An AgeingData Object consists of a list ageing information.

##  Importing the package
To properly use the Object you should import the package using the following import: <br />
```import mods.ageingmobs.AgeingData;```

## Constructing AgeingData
To construct an AgeingData Object you need to insert the following parameters (ageTime is in seconds) <br />```String uniqueID, MCEntityType entity, String entityData, MCEntityType transformedEntity, String evolvedEntityEntityData, int ageTime```<br /> 
<br />
An example would be the following: <br />
`var LlamaToRavagerAgeing = new AgeingData("LlamaToRavager", <entitytype:minecraft:llama>, "", <entitytype:minecraft:ravager>, "", 300);` <br />
In 1.18.1 constructing AgeingData is done as followed: <br />
`var LlamaToRavagerAgeing = AgeingData.of("LlamaToRavager", <entitytype:minecraft:llama>, "", <entitytype:minecraft:ravager>, "", 300);` <br />

## Functions
To set the criteria(s) of an AgeingData Object you can use ``setCriteria(AgeingCriteria[] criteria)`` <br />
For information about constructing an AgeingCriteria Object see the  [AgeingCriteria page](https://github.com/Mrbysco/ageing-mobs/wiki/AgeingCriteria)

## Registering
To register the AgeingData object you can should import the ``ChangeAgeing`` package using: <br />
``import mods.ageingmobs.ChangeAgeing;`` <br />
<br />
An example would be: <br />
``ChangeAgeing.addAgeing(LlamaToRavagerAgeing);`` (Which would register the example above) <br />
<br />
``ChangeAgeing.replaceAgeing(LlamaToRavagerAgeing);`` (Which would replace the known AgeingData Object with the constructed one in the example below) <br />
<br />
``ChangeAgeing.removeAgeing("LlamaToRavager");`` (Which would remove the AgeingData known by the ID ``LlamaToRavager``  from the example above) <br />

## Gamestages
To make the AgeingData require the player to have a stage when an entity near them can age you can make it require one with the following function: ``setGamestage(String gamestage)`` <br />
An example would be the following: <br />
`LlamaToRavagerAgeing.setGamestage("llama");`


## Example script
An example script that makes a llama turn into a Ravager after 300 seconds of being between world time 0 and 10000 [Here](https://gist.github.com/Mrbysco/84bdab3eced51421dc596e525651e83c)

