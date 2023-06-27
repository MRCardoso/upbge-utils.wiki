File: **[addons/steam_worker.py](https://github.com/MRCardoso/upbge-utils/blob/master/addons/steam_worker.py)**

> :warning: **[SteamworksPy](https://github.com/philippj/SteamworksPy/archive/refs/tags/1.6.5.zip)** and **[Steamworks Sdk](https://partner.steamgames.com/downloads/steamworks_sdk_157.zip)** are required

Addon to test achievements and stats for steam with lib (steamworkPy)

## Install Automatically

![](https://github.com/MRCardoso/upbge-utils/blob/master/images/steam-worker-install.png)

<a href="https://youtu.be/jsvIdEGiiqY" target="_blank" title="Youtube" style="text-decoration: none">
<img src="https://www.vectorlogo.zone/logos/youtube/youtube-icon.svg" alt="marlon" width="40" />
</a>


### Props
* **SteamworksPy Version:** (String) The Release Tag of SteamworksPy
* **Steam Sdk Version:** (String) The version of the Steam Sdk
* **App ID:** (String) The APP ID of your game
* **Install:** (Button) Download and move the required files into the UPBGE folder(Same that Manually does)

## Install Manually

Inside the UPBGE folder installation copy the below files

**File/Directory**  | **Origin**
--------- | -----------------------:
**SteamworksPy64.dll**  | `SteamworksPy/SteamworksPy-1.6.5/redist/windows`
**steamworks**  | `SteamworksPy/SteamworksPy-1.6.5/`
**steam_api64.dll**  | `Steamworks/sdk/redistributable_bin/win64`
**steam_api64.lib**  | `Steamworks/sdk/redistributable_bin/win64`
**steam_appid.txt**  | Create this file with steam [APPID](https://partner.steamgames.com/doc/features/achievements/ach_guide)


## Usage

![](https://github.com/MRCardoso/upbge-utils/blob/master/images/steam-worker-installed.png)

### Reset all:
* **Achievements Too:** (Bool) reset achievements too
* **Reset Stats:** (Button) reset all statistics

### Achievements:
* **Name:** (Enum) List of Achievements
* **Action:** (Enum[set,get,clean]) List of actions to process the achievement
* **`Refresh`:** (Button) Refresh List of Achievements
* **`Invoke`:** (Button) Run the Action selected by the achievement Name

### Stats:
* **Name:** (String) Name of the statistic
* **Action:** (Enum[set,get]) List of actions to process the statistic
* **Value:** (Int) value to save into Action set
* **`Invoke`:** (Button) Run the Action selected by the statistic Name