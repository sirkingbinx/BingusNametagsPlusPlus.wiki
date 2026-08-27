This guide is a one-stop guide to working with custom plugins, updating your personal settings, and knowing what each setting does exactly.
While tooltips are displayed on all settings, some are a little unclear to non-technical users and this guide should help you solve that problem.

## Table of Contents
- [Before You Begin](#before-you-begin)
- [UI](#ui)
- [Config Options](#config-options)
    - [Nametag](#nametag)
    - [Icons](#icons)
    - [Network](#network)
- [Custom Fonts](#custom-fonts)
- [Plugins](#plugins)

## Before You Begin
The *data folder* refers to the folder where user data such as plugins, configurations, logs, and other non-essential data is stored. You can find this folder two different ways:
- Open Gorilla Tag, open the UI (right shift), go to the *About* tab, and click "Data Folder"
- Go to the folder where you have Gorilla Tag installed, then open the `BingusNametags++` folder.

For writing custom plugins, please see [this article instead](https://github.com/sirkingbinx/BingusNametagsPlusPlus/wiki/Creating-Custom-Plugins).

## UI
The UI is the easiest way to manage your settings. It has sliders and buttons to make changing your settings simpler than using a configuration file. You can open the UI by pressing the right `SHIFT` key on your keyboard.

All of your settings are separated into different tabs (because there are a lot of them), which are labelled as followed:
- `Nametag`: Contains globally used nametag settings, such as the nametags distance from the player's head, the font size, where you can see the nametag, etc.
- `Icons`: Handles how icons are displayed on the default name tag. You can disable platform and custom user icons.
- `Network`: Customize how your nametag looks to other people. You can change the text color and how the text is stylized.
- `Plugins`: This is where you manage all of your installed custom name tags. You can enable/disable plugins, or press the "Inspect" button to view what nametags a plugin will manage.
- `About`: Version info, beta testers & supporters. You will probably never have to touch this tab.

## Config Options
> [!NOTE]
> Settings are formatted as `[TAB] > [SETTING NAME]`. To find any setting, see below:
> - **UI**: Click the tab with the same name and look for the label with the config option name.
> - **Config File (config.cfg)**: Find the header of the same name (formatted as `[TabName]`) and look for the config value.

### Nametag
- `Nametag > Nametags`: Whether nametags are shown globally. You can also disable this with ComputerInterface or GorillaInfoWatch by disabling the `BingusNametags++` plugin.
- `Nametag > Display`: Choose what views nametags are rendered in. You can disable the third person view to stop nametags from being displayed on your PC.
- `Nametag > Size`: The size of nametag fonts.
- `Nametag > Offset`: The distance between the center of the gorilla's body and the nametag. For plugins, the offset is based on what this value is (eg. an offset of 0f is the exact offset you have selected)
- `Nametag > Sanitize Nicknames`: "clean" nicknames displayed on nametags for bad words, invalid formats, and more. This is the same as the name displayed on the gorilla's chest. 
- `Nametag > Match Nametag Color`: Use the color of the gorilla's chest nametag for the default nametag, which gives special colors to VIM (Very Important Monke) members and any other special nametag color. This was previously named GorillaFriends integration.

### Icons
- `Icons > Icons`: Enables custom icons on the default nametag.
- `Icons > Special User Icons`: Shows special icons for select players, including beta testers, supporters, and developers (hi)
- `Icons > Platform Icons`: Displays an icon representing the platform of the player (eg. SteamVR, Rift, Quest)

### Network
- `Network > Custom Nametags`: Customize how your nametag looks for other BingusNametags++ users, including color and font style. This is networked with properties which may expose BingusNametags++ to mod checkers (such as BDILI and other "checkers")
- `Network > View Other Nametag Styles`: Apply custom styles of other BingusNametags++ users who have "Custom Nametags" enabled.
- `Network > Auto-Update Mode`: Changes how the Auto Updater checks and applys updates. You can set it to `Full` to have the mod automatically update and install at startup, `Prompt` to ask you before updating, and `Off` to disable the system.

## Custom Fonts
You can also use your own font instead of the provided font ([JetBrains Mono](https://www.jetbrains.com/lp/mono/)) by adding a `.ttf` or `.otf` file into the data folder. If you are already running your game, press Refresh to automatically reload config (including fonts).

## Plugins
BingusNametags++ allows other mods to add information to their own nametags. If you are looking to create one, see [Creating Custom Plugins](https://github.com/sirkingbinx/BingusNametagsPlusPlus/wiki/Creating-Custom-Plugins).

If a regular mod boasts custom nametag support, you should see the file extension to know where to place it.
- `.nametag`: This is a mod that only implements custom nametags. It is manually loaded into the game by BingusNametags++, so place it in the `nametags` folder in your data folder (which can also be opened by pressing UI > Plugins > Open Nametags Folder).
- `.dll`: Most likely, this is a regular mod. Install it in your mods folder. In the cases that you're sure it's not a mod, follow the steps for the `.nametag` extension.