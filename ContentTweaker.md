Early draft of documenting the ContentTweaker integration

# Extended Material Builder
Use this package instead of `mods.contenttweaker.tconstruct.MaterialBuilder` to make materials that are compatible with Construct's Armory armor! This has all of the functionality of the original package, plus additional functionality to provide armor capabilities. If you use this package at all, you do not need the original one.

Please prime yourself with the original [Material Builder](https://crafttweaker.readthedocs.io/en/latest/#Mods/ContentTweaker/Tinkers_Construct/MaterialBuilder/) documentation, as this documentation will assume familiarity and will only address the differences in usage.

## Importing the class
Instead of the original package, please import the following:

`import mods.contenttweaker.conarm.ExtendedMaterialBuilder`

## Creating a material
Instead of the original method, please use the following:
```
//mods.contenttweaker.conarm.ExtendedMaterialBuilder.create(String identifier);
val myMat = mods.contenttweaker.conarm.ExtendedMaterialBuilder.create("kindlich_mat");
```
## Material Traits
New possible values for `dependency` are:
* `"core"`
* `"plates"`
* `"trim"`

## Material Stats
Remember to implement these as only armor parts whose stats have been added will be built!
```
myMat.addCoreMaterialStats(float durability, float defense);
myMat.removeCoreMaterialStats();


myMat.addPlatesMaterialStats(float modifier, float durability, float toughness);
myMat.removePlatesMaterialStats();


myMat.addTrimMaterialStats(float durability);
myMat.removeTrimMaterialStats();
```

# Armor Trait Builder
Use this package instead of `mods.contenttweaker.tconstruct.TraitBuilder` to make traits for Construct's Armory armor!

Do not use this for building traits for tools.

Please prime yourself with the original [Trait Builder](https://crafttweaker.readthedocs.io/en/latest/#Mods/ContentTweaker/Tinkers_Construct/TraitBuilder/) documentation, as this documentation will assume familiarity and will only address the differences in usage.

## Importing the class
Instead of the original package, please import the following:

`import mods.contenttweaker.conarm.ArmorTraitBuilder`

## Creating a trait
Instead of the original method, please use the following:
```
//create(String identifier);
val myTrait = mods.contenttweaker.conarm.ArmorTraitBuilder.create("kindlich_test");
```

## Adding Functionality

### onArmorTick
Called each tick when wearing the armor
Parameters:
* A Trait Representation representing the current used `trait`
* An IItemStack representing the worn `armor`
* An IWorld representing the `world`
* An IPlayer representing the `player`

**Returns nothing.**

Created using:
```
myTrait.onArmorTick = function(trait, armor, world, player) {
    //CODE
};


```
