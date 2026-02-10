# Configuration
This guide is a one-stop guide to working with custom plugins, updating your personal settings, and knowing what each setting does exactly.
While tooltips are displayed on all settings, some are a little unclear to non-technical users and this guide should help you solve that problem.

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
> Settings are formatted as `[TAB] > [SETTING NAME]`.

`Nametag > Nametags`: Whether nametags are shown globally. You can also disable this with ComputerInterface or GorillaInfoWatch.