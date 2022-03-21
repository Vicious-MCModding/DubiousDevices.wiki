The Compactor is an overworld machine made primarily from deepslate, a metal block, and a piston. 
# Construction
### Materials:
* 1 Piston
* An [Output](https://github.com/Vicious-MCModding/DubiousDevices/wiki/Input-and-Output-Blocks#outputs) Block
* An [Input](https://github.com/Vicious-MCModding/DubiousDevices/wiki/Input-and-Output-Blocks#inputs) Block
### Video Tutorial (WIP)

# Recipes
## Viewing:
Use ```/devicerecipe Compactor view``` to open a GUI.
## Default Recipes:
By default the compactor acts as an item compressor, converting ingots into blocks. There are no special mechanics for recipes in this device.
## Material Value:
The material value of the block below the piston on the bottom of the multiblock affects the processing speed of recipes with the flag CANBEACCELERATED. The time reduction is equal to (1/MV). With Netherite the time taken to process the recipe will be 0.25 as normal.
## Adding and Removing Recipes
### Via Command
Calling ``` /devicerecipe Compactor add ``` will open a recipe creation GUI.
Calling ``` /devicerecipe Compactor remove ``` will open a recipe removal GUI.
### Via Script
After the game has loaded for the first time, all default recipes will be generated in: plugins/recipes/dubiousdevices/Compactor.txt.
To remove a recipe, simply delete it from the document.
To add a recipe, see [RecipeLang](https://github.com/Vicious-MCModding/DubiousDevices/wiki/RecipeLang) for more information.
### Valid Flags
- NONBT: Ignores damage and other data. Enabled by default for all recipes.
- CANBEACCELERATED: Allows processing acceleration.