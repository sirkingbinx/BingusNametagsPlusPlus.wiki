As BingusNametags++ is an open-source project, someone, somewhere, will want to build it from source with their own modifications. If you're reading this, that person is probably you, so I'll teach you how.

The build process is not as straightforward for `1.4.0` and above due to the support of another mod loader, [MelonLoader](https://melonwiki.xyz), so this should help you with that.

## Dependencies
- BepInEx 5.x or MelonLoader 1.7.2+
- Gorilla Tag (obviously)
- .NET 10 (or another C# compiler which supports C# version 14 or greater)

## Build the thing
Once you have downloaded or forked the source code, open the folder in your favorite editor and navigate to the `Directory.Build.props` file. Near the top, you should find a group of variables that looks like this.
```csproj
<PropertyGroup>
    <!-- Set this to either "MELONLOADER" or "BEPINEX" exactly. -->
    <Loader>MELONLOADER</Loader>
    <!-- Path to your Gorilla Tag install dir -->
    <GamePath>C:\Program Files\Meta Horizon\Software\Software\another-axiom-gorilla-tag</GamePath>
</PropertyGroup>
```
Change them appropriately based on your environment (where is gorilla tag & what did you mod it with?). For people who have modded for a while, your loader is most likely `BEPINEX`.

You can build the project with Visual Studio by pressing `Ctrl + Shift + B`. The plugin should automatically be placed in the right plugins folder.