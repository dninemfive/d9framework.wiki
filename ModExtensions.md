# Overview
`DefModExtension`s are custom fields modders can add to `Def`s to create custom behavior. D9 Framework adds some mod extensions which generally interact with [Harmony patches](https://github.com/dninemfive/d9framework/wiki/Harmony-patches).

Use them by adding a `modExtensions` node to the appropriate defs or with the vanilla `PatchOperationAddModExtension`.

Example:
```xml
<ThingDef>
    <!-- don't forget the other fields! -->
    <modExtensions>
        <li Class="D9Framework.CompsToAddWhenStuff">
            <comps>
                <li Class="D9Framework.CompProperties_SelfRepair">
                    <tickInterval>250</tickInterval>
                </li>
            </comps>
        </li>
    </modExtensions>
</ThingDef>
```

## CompsToAddWhenStuff
If the [CompFromStuff](https://github.com/dninemfive/d9framework/wiki/Harmony-patches#compfromstuff) patch is enabled, adds the specified comps to any `ThingWithComps` created with the parent `ThingDef` as a stuff.

*Note: many `Thing`s are set to never tick by default. You may need to change their `tickerType` to make certain comps work.*

### XML Fields
`<comps/>`: A list of `CompProperties`, which will be instantiated as if included in the target `Thing`'s def. 

## UseNegativeFertility
If the [Negative Fertility Patch](https://github.com/dninemfive/d9framework/wiki/Harmony-patches#negative-fertility-patch) is enabled, causes the parent `Plant` to grow at a rate inversely, rather than directly, proportional to the fertility of the terrain it is grown in.

The effective fertility of a tile is the fertility of the most fertile natural terrain minus the fertility of the current terrain.

### XML Fields
`<minFertility/>` (default: 0.05): the minimum possible effective fertility. 
`<maxFertility/>` (default: 1.4): the maximum possible effective fertility.