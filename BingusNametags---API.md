## Mod Developers
Additionally to the [custom plugin system](https://github.com/sirkingbinx/BingusNametagsPlusPlus/wiki/Creating-Custom-Plugins), mods can use BingusNametags++ 1.5.0+ to implement their own nametags and manage their visibility.

```cs
// don't forget your using directive
using BingusNametagsPlusPlus;
using BingusNametagsPlusPlus.APIClasses;

// Have a nametag? Inject it yourself and manage it's visibility:
ManagedNametag manageableThingymabob = API.CreateNametag<MyCoolNametagType>();

manageableThingymabob.Enabled = true; // enable/disable it yourself
```

This is more targetted towards all-in-one clients or casting camera mods which need direct access to BingusNametags++ settings without user intervention.

## Nametag Developers
There are a couple useful methods in the API you can use to help build nametags.

```cs
foreach (var rig in VRRigCache.ActiveRigs)
{
    var platform = API.GetPlatform(rig); // returns Platform enum
    var badges = API.GetBadgeData(rig); // returns list of Badge enums that the user owns

    var defaultText = API.GetDefaultNametagText(rig); // You can specify overrides for all of the content on the default nametag here.
}
```