> This page is updated for version 1.0.5

> [!NOTE]
> This guide is written for version `1.0.5` and may not be accurate for other versions; for installing other versions, check the [reversions](https://github.com/Subject-Team/SLib/wiki/Installation-guid/_history).

To start using SLib, follow these steps:

### Step1: Install SLib Main Script 
1. **Get SLib Main Script**: Download and copy `SLib.gd` in your project directory. [Download from releases](https://github.com/Subject-Team/SLib/releases)
2. **AutoLoad Setup**: Go to `Project Settings > Auto Load`, and add `res://SLib.gd` with the name `SLib` in project autoload.

### Step2: Install SLibConfig Plugin
1. **Get SLibConfig**: Download `SLibConfig.zip` from [releases](https://github.com/Subject-Team/SLib/releases).
2. **Import Plugin**: Open your project, go to `AssetLib`, click on `Import...` and import `SLibConfig.zip` file.
3. **Activate Plugin**: Go to `Project > Project Settings > Plugins` and set `SLibConfig` status to enable.
4. **Remove Plugin Zip**: Now you can remove `SLibConfig.zip`.

### Step3: Activate Automation
See [here](https://github.com/Subject-Team/SLib/wiki/Automation) for set up automation system.

### Step4: Finishing Installation
1. **Reload Project**: To apply changes use `Project > Reload Current Project`.
2. **Check Plugin**: Go to `Project > Project Settings > General`, Turn on `Advanced Settings` and search `SLib/`, if you have settings in `SLib/` plugin installed. (If you haven't `SLib/` run your project with `F6` and try again)
3. **Check Script**: Open a GDScript file and paste this code in the file and wait a few moments, if you do not receive an error, the installation is complete, and you can erase the code:
```gdscript
func _ready():
    SLib.MergeUnique([2],[3])
```
4. **Check Automation**: Write `Save "Test" in "res://Test.save"` and press enter or right-arrow, if code changed to `SLib.SaveFile("res://Test.save", "Test")` automation setup is correct.

### Finish
Congratulations, now you can use all the features of SLib!
