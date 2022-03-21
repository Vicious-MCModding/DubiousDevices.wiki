Material Values are a major mechanic of the plugin that changes how machines interact with certain blocks.

# Hard Coded Values
These blocks have their material value hardcoded for fairness
* Oxidized Copper Blocks: 0
* Copper Blocks: 1
* Iron and Gold blocks: 2
* Diamond and Emerald blocks: 3
* Netherite Blocks: 4

# Formulaic
All other blocks have their material values calculated by the formula: 2log10(BLOCKHARDNESS)
For Iron blocks, which have a hardness of 5, this value is 1, so on average most blocks will have a value of 0 or 1, and even blocks with hardness of 30, such as ancient debris only have a value of 2.

# Machine Functionalities
* In the [Crusher](https://github.com/Vicious-MCModding/DubiousDevices/wiki/Crusher#extra-drops-recipes), the material value of the crushing block (the block pushed by the sticky piston) increases the maximum extra drops in certain recipes.