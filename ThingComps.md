# Overview
`ThingComp`s are extensions you can add to `ThingDef`s, as long as their class is `ThingWithComps` or a derivative thereof (for example, `Apparel`). D9 Framework adds a few comps, as well as a method to add Stuff which apply comps to Things made from that Stuff.

## CompWithCheapHashInterval
<sup>*Added in 0.0.1* • *[source](https://github.com/dninemfive/d9framework/blob/master/Source/D9Framework/Comps/CompWithCheapHashInterval.cs)*</sup>

An implementation of a `ThingComp` with tick distribution.

When you use the `Rare` tickerType, everything with that tickerType ticks at the same time, every 250 ticks. While these reduce lag on net, they can generate spikes and/or microstuttering. Using an offset based on the parent `Thing`'s hash, however, `CompWithCheapHashInterval` spreads that lag around, resulting in a smoother experience. 

Because it caches the `HashOffset()`, it's a lot faster than calling that method on each tick, which would normally make tick distribution not worth it.

## CompSelfRepair
<sup>*Added in 0.0.1* • *[source](https://github.com/dninemfive/d9framework/blob/master/Source/D9Framework/Comps/CompSelfRepair.cs)*</sup>

A basic example implementing `CompWithCheapHashInterval`. Repairs the parent `Thing` with the specified tick delay.

### XML Fields
`<tickInterval/>`: The number of ticks between each repair pulse. Specifically, when `TicksAbs` mod `TicksPerRepair` is 0, the parent item's HP will increase by 1.

## CompValidator
<sup>*Added in 0.0.1* • *[source](https://github.com/dninemfive/d9framework/blob/master/Source/D9Framework/Comps/CompValidator.cs)*</sup>

A comp which checks the parent `Building` against its `PlaceWorker`s and destroys or minifies it if in an invalid location. An example use case is alongside `PlaceWorker_RoofHanger`, to remove the RoofHanger if its location is no longer roofed.

### XML Fields
`<tickInterval/>`: The interval at which the parent's location will be validated.