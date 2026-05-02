Additionally to the [custom plugin system](https://github.com/sirkingbinx/BingusNametagsPlusPlus/wiki/Creating-Custom-Plugins), mods can use BingusNametags++ 1.5.0+ to implement their own nametags and manage their visibility.

```cs
// don't forget your using directive
using BingusNametagsPlusPlus;
using BingusNametagsPlusPlus.APIClasses;

// Have a nametag? Inject it yourself and manage it's visibility:
ManagedNametag manageableThingymabob = API.CreateNametag<MyCoolNametagType>();

manageableThingymabob.Enabled = true; // enable/disable it yourself
```