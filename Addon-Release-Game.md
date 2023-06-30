File: **[addons/release_game.py](https://github.com/MRCardoso/upbge-utils/blob/master/addons/release_game.py)**

> :warning: **[BPPlayer](https://blenderartists.org/t/bpplayer/1126605/7)** is required to export the game

## pre-requirements
> ℹ️ I recommend doing this into a version `release.blend` of this project (e.g.: `file` -> `Save As...`)
 - [x] go to `file`-> `External Data` -> `Pack All Into .blend`, and save

---

![](https://github.com/MRCardoso/upbge-utils/blob/master/images/release-game.png)

<a href="https://youtu.be/wXIbd4h6vWQ" target="_blank" title="Youtube" style="text-decoration: none">
<img src="https://www.vectorlogo.zone/logos/youtube/youtube-icon.svg" alt="marlon" width="40" />
</a>

> ℹ️ : if you create a file name `release_game.txt` into UPBGE folder, the (Upbge path, BPPlayer example, Bpplayer exe, ReHacker exe) respective props will be auto-fill from this file
### Props
* **Game name:** (String) the name of the game
* **Resize images:** (Bool) Reside images in prepare build
* **Size:** (Enum[254, 512, 1024]) Available dimensions to resize texture/images
* **Upbge path:** (String) Path of your upbge installation
* **Source path:** (String) Path of your .blend project
* **Release path:** (String) Path of your game exported and .exe
* **BPPlayer example:** (String) Path to BPPlayer.exe
* **Bpplayer exe:** (String) Path to BPPlayerGUI.exe
* **ReHacker exe:** (String) Path to ResourceHacker.exe

### Operator
* **`Step 1 Prepare`:** import into .blend the python scripts and resize images for predefined sizes
    - [ ] import external Python scripts inside .blend
    - [ ] If *`Resize images`* True Resize images

* **`Step 2 Release`:** Export game engine files and core, and prepare runtime to export into BPPlayer
    - [ ] Remove old *`Release path/Game name`* folder
    - [ ] Import files from UPBGE engine into *`Release path/Game name`*
    - [ ] Copy from UPBGE **steam_appid.txt** if it exists
    - [ ] If *`Source path`* is set copy **readme** and **storage/*** (if exists) into *`Release path/Game name`*
    - [ ] Move the *`BPBPPlayer example`* into *`Release path/Game name/Game name.exe`*
    - [ ] Open *`Bpplayer exe`* to export game
    - [ ] If *`ReHacker exe`* is set open ResourceHacker to change the icon

* **`Step 3 Generate a zip file`:** Create a zip file for the game released
    - [ ] Remove old *`Release path/Game name.zip`*
    - [ ] Generate new *`Release path/Game name.zip`*