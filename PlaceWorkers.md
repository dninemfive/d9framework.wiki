# Overview
`PlaceWorker`s can be applied to buildings to impose specific requirements on where they can be placed. If used with this mod's [`CompValidator`](https://github.com/dninemfive/d9framework/wiki/ThingComps#CompValidator), they can also be used to destroy or minify any building which no longer fits these requirements.

## PlaceWorker_AgainstWall
Requires that the building be placed adjacent to and facing away from a wall.

## PlaceWorker_OnWall
Requires that the building be placed on a wall and not on top of another instance of the same object facing in the same direction. Requires `clearBuildingArea` in the building's def to be `false`, as otherwise pawns will deconstruct the wall you're placing it on.

Note: May require some or all of the following settings, pending testing:

- `fillPercent` less than 1

- `building/isEdifice` false

## PlaceWorker_Roofed
Requires that the building be placed under a roof.

## PlaceWorker_RoofHanger
Requires that the building be placed under a roof and not on top of anything which would block the roof. Also disallows placement if placed in the same region as another RoofHanger.