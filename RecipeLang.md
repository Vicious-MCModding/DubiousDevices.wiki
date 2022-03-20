RecipeLang is the recipe scripting language used by various machine recipe handlers in the plugin. It works as follows:
```
INPUTS~OUTPUTS~FLAGS;
```
### INPUTS and OUTPUTS
A list of ItemStacks in the format:
```
<MATERIALNAME*COUNT>,<M2*C2>
```
A list of all material names can be found here: [MaterialNames](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

If you only need one item, a *1 is not required.
### Flags
Flags are a list of strings that the recipe handler may use to determine other aspects of a recipe.
They follow this format: Flag1,Flag2,Flag3,Flag4
Flags that aren't applicable to a recipe will be ignored.
# Example 
Yields a recipe that takes in a Warped Stem and outputs 4 Warped Planks and has the ALLOWEXTRAOUTPUTS flag. Depending on the machine this is used in, the ALLOWEXTRAOUTPUTS flag may or may not have an effect.
```
<WARPED_STEM>~<WARPED_PLANKS*4>~ALLOWEXTRAOUTPUTS;
```