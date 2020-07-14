# Overview
My Harmony patches are useful hooks designed to extend certain methods without needing further patching of the same method. Each can be individually disabled in the mod settings if you enable debug mode. 

## CompFromStuff <sup><sup>[source](https://github.com/dninemfive/d9framework/blob/master/Source/D9Framework/Harmony/CompFromStuff/CompFromStuff.cs)</sup></sup>
Allows modders to make Stuff which applies comps to any Things made with that Stuff. An example implementation is creating a self-repairing material using `CompSelfRepair`. 

Simply apply the [`CompsToAddWhenStuff`](https://github.com/dninemfive/d9framework/wiki/ModExtensions#compstoaddwhenstuff) ModExtension to any Stuff.

## Deconstruct Return Fix
Fixes the bug where vanilla is incapable of returning 100% of items when deconstructing a building, even if the building is set to return 100%.

## Orbital Trade Hook
_Thanks to [lbmaian](https://github.com/lbmaian) for the new, more elegant, implementation._

Allows modders to easily add custom trade beacons by extending `D9Framework.Building_CustomTradeBeacon`. Simply implement `TradeableCells()` and you're good to go!

## Carry Mass Framework
_Generously contributed by [ElminsterAU](https://github.com/ElminsterAU)._

Provides a framework for modifying the mass a pawn can carry and the mass different items have depending if they are carried as gear or inventory. For more details see the [stats page](https://github.com/dninemfive/d9framework/wiki/Stats#carry-mass-framework) and the [example page]().

## Negative Fertility Patch

Allows modders to use the [`UseNegativeFertility`](https://github.com/dninemfive/d9framework/wiki/ModExtensions#usenegativefertility) ModExtension to create plants which grow faster on poorer soil.