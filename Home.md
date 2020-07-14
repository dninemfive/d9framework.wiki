Welcome to the wiki for D9 Framework! Everything should hopefully be easily found in the sidebar. If you have any questions, don't hesitate to contact me on the [Rimworld discord](https://discord.gg/rimworld). 

# For Modders
To use features of this mod, simply load it before your own mod; users will need to do so as well. To help them out, you can add these lines to your `About.xml`:
```xml
<loadAfter>
    <li>dninemfive.d9framework</li>
</loadAfter>
<modDependencies>
    <li>
        <displayName>D9 Framework</displayName>
        <packageId>dninemfive.d9framework</packageId>
        <downloadUrl>https://github.com/dninemfive/d9framework/releases</downloadUrl>
        <steamWorkshopUrl>steam://url/CommunityFilePage/2037445541</steamWorkshopUrl>
    </li>
</modDependencies>
```
The `loadAfter` entry will tell the game to auto-sort your mod after this one, and the `modDependencies` one will notify users when this mod is missing from their load order and give them a link to download it either from here or from Steam.