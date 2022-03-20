# WIP CONTENT
# Construction:

# Mechanics:
### Breaking:
The block in front of the autominer will only break if the tool in the dispenser can break the block. The speed of the breaking process is dependent on the block and the tool used. Efficiency will spend the breaker up.
### Dispenser Tool:
The device requires a tool in the dispenser to work. The enchantment of this tool will be applied to the device. On breaking the block, a damage tick MAY be applied to the tool depending on the mechanic below this one. Tools with unbreaking will still work as if they were used by a player and may take no damage. If the tool reaches 1 durability (I think they can actually reach 0 before breaking but this is to be safe) the auto miner will stop working and wait for replacement.
### Material Value:
The material value of the two blocks behind the dispenser will contribute to a chance to not lose durability. The formula for chance this is (1-1/(total material value)). With Netherite blocks the chance to avoid losing durability is 7/8. This also stacks with unbreaking.