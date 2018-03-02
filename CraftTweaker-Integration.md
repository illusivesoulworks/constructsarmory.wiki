Early draft of documenting the CraftTweaker integration.

Example script:

`val stone = <conmat:stone> `
//This grabs the material "stone", change stone to any material you want to edit

**stone.durabilityCore=99 **
//Sets the durability factor for the "core" part of the stone material to 99

**stone.durabilityPlates=99 **
//^Same as above for the "plates" part

**stone.durabilityTrim=99** 
//^Same as above for the "trim" part

**stone.modifier=99 **
//Sets the durability modifier for the "plates" part to 99

**stone.armor=[1, 2, 3, 4] **
//Sets the armor values for the "core" part to 1 (feet), 2 (legs), 3 (chest), and 4 (head)

**stone.toughness=99 **
//Sets the toughness for the "plates" part to 99