Welcome to the wiki for D9 Framework! Every feature in the latest release version can be found in the sidebar. If you have any questions, don't hesitate to contact me on the [Rimworld discord](https://discord.gg/rimworld). 

Upcoming features can be found [here](https://github.com/dninemfive/d9framework/projects/1).

# For Modders
To use features of this mod, simply load it before your own mod; users will need to do so as well. 

## In-Game
To help them out, you can add these lines to your `About.xml`:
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

## On Steam
To make sure people have D9 Framework before subscribing to your mod, do the following:

1. Subscribe to or favorite D9 Framework [on Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2037445541).

2. After uploading, go to the "Add/Remove Required Items" screen on your mod's page.
![Go to "Add/Remove Required Items" (in the red box)](https://i.imgur.com/JvVNhFI.png)

3. Select D9 Framework from either the "Items in your Favorites" or "Subscribed Items" tabs and then click "Save and Continue". 
![Select D9 Framework from either of the two tabs on the right.](https://i.imgur.com/Wmdmc5B.png)

4. You should see D9 Framework listed as a requirement on your mod page. If not, refresh to check or go back to step 2.
![Success!](https://i.imgur.com/wS0MVe3.png)