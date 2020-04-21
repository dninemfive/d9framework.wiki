# Overview
My Harmony patches are useful hooks designed to extend certain methods without needing further patching of the same method. Each can be individually disabled in the mod settings if you enable debug mode. 

## CompFromStuff
Allows modders to make Stuff which applies comps to any Things made with that Stuff. An example implementation is creating a self-repairing material using `CompSelfRepair`. 

Simply apply the `CompsToAddWhenStuff` ModExtension to any Stuff.

### XML Fields
`<comps/>`: A list of `CompProperties`, which will be instantiated as if included in the parent `Thing`'s def. 

## Deconstruct Return Fix
Fixes the bug where vanilla is incapable of returning 100% of items when deconstructing a building, even if the building is set to return 100%.

## Orbital Trade Hook
Allows modders to easily add custom trade beacons by extending `D9Framework.Building_CustomTradeBeacon`. Simply implement `TradeableCells()` and you're good to go!

## ForceAllowPlaceOver Fix
_Currently broken and disabled by default._

Supposed to fix a vanilla bug which prevents PlaceWorkers from allowing things to be placed on top of walls. Specifically, it always allows buildings to be placed if one of their `placeWorkers`' `ForceAllowPlaceOver()` methods returns `true`.

## Carry Mass Framework
_Generously contributed by [ElminsterAU](https://github.com/ElminsterAU)._

Provides a framework for modifying the mass a pawn can carry and the mass different items have depending if they are carried as gear or inventory. For more details see the [stats page](https://github.com/dninemfive/d9framework/wiki/Stats#carry-mass-framework) and the [example page]().