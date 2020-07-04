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
                <li Class="D9Framework.CompSelfRepair">
                    <tickInterval>250</tickInterval>
                </li>
            </comps>
        </li>
    </modExtensions>
</ThingDef>
```

## 