> This page is updated for version 1.0.6

> [!NOTE]
> This guide is written for version `1.0.6` and may not be accurate for other versions; for installing other versions, check the [reversions](https://github.com/Subject-Team/SLib/wiki/Installation-guid/_history).

To start using SLib, follow these steps:

### Step1: Install SLib Plugin
#### From GitHub
1. **Get SLib Plugin**: Download `SLibPlugin.zip` from [releases](https://github.com/Subject-Team/SLib/releases).
2. **Import Plugin**: Open your project, go to `AssetLib`, click on `Import...` and import `SLibPlugin.zip` file.
3. **Activate Plugin**: Go to `Project > Project Settings > Plugins` and set `SLibConfig` status to enable.
4. **Remove Plugin Zip**: Now you can remove `SLibPlugin.zip`.
#### From Asset Library
1. **Open Asset Library:** If you haven't opened your project, open it and go to AssetLib from the top of the page.
2. **Download SLib:** Search for SLib in the search section and download it.
3. **Install SLib:** Select the Install... option, in the window that opens, click the right arrow to select the files to install, then select as shown below and click Install.

<img src="https://github.com/user-attachments/assets/8c093e4b-1ec1-4b97-9a26-cd943eb2aa20" alt="Installation" width="500">

4. **Activate Plugin**: Go to `Project > Project Settings > Plugins` and set `SLibConfig` status to enable.

### Step2: Activate Automation
See [here](https://github.com/Subject-Team/SLib/wiki/Automation) for set up automation system.

### Step3: Finishing Installation
1. **Reload Project**: To apply changes use `Project > Reload Current Project`.
2. **Check Plugin**: Go to `Project > Project Settings > General`, Turn on `Advanced Settings` and search `SLib/`, if you have settings in `SLib/` plugin installed. (If you haven't `SLib/` run your project with `F6` and try again)
3. **Check Script**: Open a GDScript file and paste this code in the file and wait a few moments, if you do not receive an error, the installation is complete, and you can erase the code:
```gdscript
func _ready():
    SLib.merge_unique([2],[3])
```
4. **Check Automation**: Write `save "Test" in "res://Test.save"` and press enter or right-arrow, if code changed to `SLib.save_file("res://Test.save", "Test")` automation setup is correct.

### Finish
Congratulations, now you can use all the features of SLib!
