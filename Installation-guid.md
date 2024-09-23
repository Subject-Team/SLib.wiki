> This page is updated for version 1.0.6

> [!NOTE]
> This guide is written for version `1.0.6` and may not be accurate for other versions; for installing other versions, check the [reversions](https://github.com/Subject-Team/SLib/wiki/Installation-guid/_history).

To start using SLib, follow these steps:

### Step1: Install SLib Plugin
- From AssetLib (Older version - NOT RECOMMENDED)
1. **Find SLib in AssetLib**: Open your project, Go to `AssetLib` and search for `SLib` or `Subject Library`
2. **Download and Install**: Click on library and use `Download` and `Install` options.
3. **Activate Plugin**: Go to `Project > Project Settings > Plugins` and set `SLibConfig` status to enable.
- From GitHub (Latest version - RECOMMENDED)
1. **Get SLib Plugin**: Download `SLibPlugin.zip` from [releases](https://github.com/Subject-Team/SLib/releases).
2. **Import Plugin**: Open your project, go to `AssetLib`, click on `Import...` and import `SLibPlugin.zip` file.
3. **Activate Plugin**: Go to `Project > Project Settings > Plugins` and set `SLibConfig` status to enable.
4. **Remove Plugin Zip**: Now you can remove `SLibPlugin.zip`.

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
