### THIS IS NOT YET IMPLEMENTED!

The HeavyFurnace is an overworld machine made primarily from deepslate and a large amount of metal blocks. 
# Construction
### Materials:
### Video Tutorial
# Smelting Chamber
The Heavy Furnace features a smelting chamber which can only be constructed out of metal blocks including Copper, Iron, Gold, and Netherite. The average material value of this chamber impacts the chance to gain extra outputs and also increases the burn time of fuel.
# Recipes
## Important info:
The Heavy furnace actually has what's known as a "combined recipe handler". It supports both recipes in the MetalSmelting handler and the HeavySmelting handlers. This means to edit HeavyFurnace recipes you will need to edit them wherever necessary. MetalSmelting recipes will often be compactible with other smelting machines (although currently the HeavyFurnace is the only one) while HeavySmelting recipes will only work in the Heavy Furnace.
## Viewing:
Use ```/devicerecipe HeavyFurnace view``` to open a GUI.
## Default Recipes:
By default, all blast furnace recipes will work in the Heavy Furnace, recipes smelting ore items will have a chance to yield an extra ingot.
## Extra Output Recipes:
The chance to gain an output is calculated by the average material value of the heavy furnace smelting chamber divided by 4. A full Netherite chamber will have a guaranteed doubling effect. Formula (avg)/4. 
## Adding and Removing Recipes
### Via Command
Calling ``` /devicerecipe HeavySmelting add ``` will open a recipe creation GUI. This will only be added to the HF recipe pool.
Calling ``` /devicerecipe MetalSmelting add ``` will open a recipe creation GUI. This will be added to the MetalSmelting recipe pool and may affect other machines.
Calling ``` /devicerecipe HeavySmelting remove ```  will open a recipe removal GUI.
Calling ``` /devicerecipe MetalSmelting remove ```  will open a recipe removal GUI.

### Via Script
After the game has loaded for the first time, all default recipes will be generated in: plugins/recipes/dubiousdevices/(HeavySmelting or MetalSmelting).txt.
To remove a recipe, simply delete it from the document.
To add a recipe, see [RecipeLang](https://github.com/Vicious-MCModding/DubiousDevices/wiki/RecipeLang) for more information.
### Valid Flags
- NONBT: Ignores damage and other data. Enabled by default for all recipes.
- ALLOWEXTRAOUTPUTS: Allows the recipe to yield extra drops dependent on material value.
