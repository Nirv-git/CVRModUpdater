
# CVRModUpdater
A ChilloutVR plugin to automatically update mods on launch

# Installation
Put `CVRModUpdater.Loader.dll` inside your **Plugins** folder

The loader will take care of downloading and will keep up to date the Core for you

# Settings
There are a few MelonPrefs that can be customized 
|MelonPref Name|Default Value|Desc|
|--|--|--|
|Display time (seconds)|3|How long, in seconds, the updater window should remain visible once complete|
|Attempt to move mods to and from Broken mods folder based on status in Remote API|true|The updater will automatically move mods in and out of the Broken folder based on the CVRMG API. Mods that are marked as Broken, but are a newer version then the latest Published build will not be touched.|
|Attempt to download missing required dependencies|true |Downloads **required** dependencies for mods you have installed|
|Also attempt to download missing OPTIONAL dependencies|false|Downloads **optional** dependencies for mods you have installed|
|Display pop up messsage box if mods are updated or moved to/from broken|true|Displays a separate message box listing any changes to your mods|
|DISABLES updating mods automatically, only notifies!|false|Disables the core feature of this Updater, but still notifies the user if updates are available|

If you want to disable automatic updates before even launching the game make sure that `doNotDownload` is set to `true` in MelonPreferences.cfg

    [CVRModUpdater]
    doNotDownload = true
     
     
     
     
     
# Build the project
 - Clone the project
 - Edit `GamePath` in `Loader/Loader.csproj` and `Core/Core.csproj` to match your game path
 - Load the project and restore the nuget packages
 - Build
