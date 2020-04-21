# Overview
Newly-added stats which modify the behavior of various in-game items.

## Carry Mass Framework
`GearMass`: Replaces the `Mass` stat when an item of apparel is worn if defined. For example, an item with a `Mass` of 2 but a `GearMass` of 1 will weigh 1 when worn and 2 when carried.

`InventoryMassReduction`: A percentage modifier which reduces the effective mass of the items pawns are carrying.

`InventoryMassReductionOffset`: An apparel stat which offsets `InventoryMassReduction`.

`CarryMass`: The amount of mass a pawn can carry.

`CarryMassOffset`: An apparel stat which offsets `CarryMass`.

