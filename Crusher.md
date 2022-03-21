The Crusher is an overworld machine made primarily from deepslate and a sticky piston. 
![](https://i.imgur.com/9iEE7lm.png)
# Construction
[![Tutorial](http://img.youtube.com/vi/RgAasw-9fww/0.jpg)](http://www.youtube.com/watch?v=RgAasw-9fww "Tutorial")
### Materials:
* 15 of Any Deepslate block
* 16 of Any Deepslate slab
* 1 of Any Copper block
* 1 Sticky Piston
* 1 of any solid, pushable block.
* An [Output](https://github.com/Vicious-MCModding/DubiousDevices/wiki/Input-and-Output-Blocks#outputs) Block
* An [Input](https://github.com/Vicious-MCModding/DubiousDevices/wiki/Input-and-Output-Blocks#inputs) Block
### Video Tutorial (WIP)
###
# Recipes
## Viewing:
Use ```/devicerecipe Crusher view``` to open a GUI.
## Default Recipes:
By default the crusher acts as a recipe reversal for recipes blocks such as glowstone and iron blocks. By feeding a crusher glowstone blocks, the block will be crushed down into 4 pieces of glowstone dust, with iron blocks the iron block will become 9 ingots of iron.
## Extra Drops Recipes:
The crusher can also process "irreversible" crafting recipes whereby an item can be converted into another but not the other way around. With these recipes, the crusher will also have a chance to yield extra items depending on the block used to crush the items.
The maximum extra items yielded is equal to the crusher block's Material Value. 
So if the material value is 4, and you are converting bones to bonemeal, you have a chance to get an additional 4 bonemeal as well as the default 3.
## Adding and Removing Recipes
### Via Command
Calling ``` /devicerecipe Crusher add ``` will open a recipe creation GUI.
Command removal is not yet supported.
### Via Script
After the game has loaded for the first time, all default recipes will be generated in: plugins/recipes/dubiousdevices/Crusher.txt.
To remove a recipe, simply delete it from the document.
To add a recipe, see [RecipeLang](https://github.com/Vicious-MCModding/DubiousDevices/wiki/RecipeLang) for more information.
### Valid Flags
- NONBT: Ignores damage and other data. Enabled by default for all recipes.
- ALLOWEXTRAOUTPUTS: Allows the recipe to yield extra drops dependent on material value.