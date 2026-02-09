> [!NOTE]
> This guide is for technical users who have knowledge of how to work with the C# programming language. If you need help with creating plugins for BingusNametags++, please see [the Discord server](https://discord.gg/SYCpaKjyU6).

## How BingusNametags++ Loads Plugins
BingusNametags++ loads plugins from three different places, in this order:
- BingusNametags++ itself: For the Default and Advanced nametags.
- BepInEx assemblies: BingusNametags++ will scan through assemblies loaded by BepInEx for nametags implemented for other mods.
- `nametags` folder: This is where `.nametag` files are stored, which are independent nametags rather than regular mods.

It will scan for any class that implements the `IBaseNametag` interface with the `BingusNametagsPlugin` attribute, so even if you have the correct attributes and code, it will not run without the interface and attribute applied.

The structure of a plugin generally looks like this, although it may be different based on your needs:
```cs
// names of any other nametags that your plugin may be incompatable with go in the last array
[BingusNametagsPlugin("plugin name", "author name", "general description of what the nametag does", ["Bad Plugin name", "Other plugin I don't like"])]
public class NametagThing : IBaseNametag
{
    [BingusNametagsNametag("nametag name", 0.5f)] // 0.5f is the offset from the default nametag, which is equal to 0f.
    public static void UpdateMyNametag(PlayerNametag nametag) {
        nametag.Text = "hi nametag this is my nametag here and i will be nametagging this nametag anyway see ya nametags as i will nametag";
    }
}
```

## `PlayerNametag` class
PlayerNametag is passed through any functions that update nametags. It represents the nametag and also represents the player (see PlayerNametag.Owner).
It does a lot more than just set text, as you can also customize the nametag with TextMeshPro rich text styles.

### General
- `Text` property: Sets the text of the nametag and applies rich text styles.
- `Size` property: Sets the percentage-based size of the nametag. The default nametag has a size of 100% (1f).

### TextMeshPro styles
- `AddStyle(string tag)` - equal to <tag></tag>
- `AddStyle(string tag, string value)` - equal to <tag="text"></tag>
- `RemoveStyle(string tag)` - removes "tag" from the rich text tags list

### Icons
- `SpriteSheet`: Sets the sprite sheet used on a nametag.