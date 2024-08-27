This page guides you to automate the use of SLib.

### Step 1: Install SLib for the project

See [here](https://github.com/Subject-Team/SLib#how-to-install) for installation guide.

Once the installation is complete, open a GDScript file. Copy and paste this code on file:
```
func _ready():
	SLib.Appear()
	SLib.BackupFile()
	SLib.Disappear()
	SLib.Exit()
	SLib.FindChildOfClass()
	SLib.FullPath()
	SLib.GetLog()
	SLib.GetProjectSetting()
	SLib.GoToScene()
	SLib.LoadFile()
	SLib.MergeUnique()
	SLib.OSOpen()
	SLib.PauseChange()
	SLib.Reload()
	SLib.ReverseDict()
	SLib.SaveFile()
	SLib.SaveLog()
	SLib.SendAlert()
	SLib.SendError()
	SLib.SendWarning()
	SLib.SetProjectSetting()
	SLib.Wait()
	SLib.expDecay()
```
Wait a few moments, if you do not receive an error, the installation is complete! Now you can erase the code.

### Step 2: Install GDScriptMacros for the project

Click on AssetLib and search for Macros and install GDScriptMacros on project.

Go to Project > Project Settings > Plugins and enable GDScriptMacros.

### Step 3: Optimize GDScriptMacros for SLib

Replace the file `res://addons/GDScriptMacros/macros.txt` with the `macros.txt` file specific to SLib. [Download from releases](https://github.com/Subject-Team/SLib/releases)

Save file and reload project. (Use Project > Reload Current Project)

### Step 4: Test automation

Open a GDScript file and type `Save "SLib" in "res://SLibTest.Save"` and press enter to run automation!

#### Default macros

`Appear %object%` to `SLib.Appear(%object%)`

`Backup %file%` to `SLib.BackupFile(%file%)`

`Disappear %object%` to `SLib.Disappear(%object%)`

`Exit` or `Close` to `SLib.Exit()`

`Find %child_type% Child in %parent%` to `SLib.FindChildOfClass(%parent%, %child_type%)`

`FPath %path%` to `SLib.FullPath(%path%)`

`GetLog` to `SLib.GetLog()`

`GetPS %ps_path%` to `SLib.GetProjectSetting(%ps_path%)`

`GoScene %name%` to `SLib.GoToScene(%name%)`

`Load %path%` to `SLib.LoadFile(%path%)`

`Merge %array1% and %array2%` to `SLib.MergeUnique(%array1%, %array2%)`

`Open %uri%` to `SLib.OSOpen(%uri%)`

`Pause` to `SLib.PauseChange(true)`

`Unpause` to `SLib.PauseChange(false)`

`Pause = %arg%` to `SLib.PauseChange(%arg%)`

`Reload` to `SLib.Reload()`

`RDict %dict%` to `SLib.ReverseDict(%dict%)`

`Save %var% in %path%` to `SLib.SaveFile(%path%, %var%)`

`SaveLog %log%` to `SLib.SaveLog(%log%)`

`Alert %text%` to `SLib.SendAlert(%text%)`

`Error` to `SLib.SendError()`

`Error %error%` to `SLib.SendError(%error%)`

`Warning` to `SLib.SendWarning()`

`Warning %warning%` to `SLib.SendWarning(%warning%)`

`Set %var% for %path% PS` to `SLib.SetProjectSetting(%path%, %var%)`

`Wait %time%` to `await SLib.Wait(%time%)`

`expDecay %arg1% %arg2% %decay% %delta% ` to `SLib.expDecay(%arg1%, %arg2%, %decay%, %delta%)`

### Step 5: Personalization automation (optional)

If you want to customize the macros, use this text:

in Godot's Script Editor write a macro and execute it by moving your caret cursor off the line. Press Enter or Right-arrow-key to do this easily without having code completion interfere. Keep in mind if the macro has arguments then you need to match the same number of words for it to execute. Lines that begin with [macro] determine what you must write inside of Godot for the macro to execute (excluding the "[macro]" prefix) Subsequent lines after the [macro] line determine the resulting text that is placed upon executing the macro. This includes blank lines too. In the [macro] line, subsequent words (encased in % if you want) determine the arguments for replacement words in the resulting text. For example; if the macro is "[macro] test %argument57%" but in Godot you write "test hello", all occurences of the resulting text's %argument57% will be replaced with "hello".

### Recommended macros

#### Fast Load
If you save file locations in `FileLocation_%var_name%` format, you can use FastLoad:
```
# GDScript file

...

var FileLocation_PlayerName = "res://PlayerName.save"
var PlayerName = "Player 1"

...

```
```
# macros.txt

...

[macro] FastLoad %arg%
%arg% = SLib.LoadFile(FileLocation_%arg%)

...

```
For use automation type `FastLoad PlayerName` to `PlayerName = SLib.LoadFile(FileLocation_PlayerName)`

#### Fast Save
If you save file locations in `FileLocation_%var_name%` format, you can use FastLoad:
```
# GDScript file

...

var FileLocation_PlayerName = "res://PlayerName.save"
var PlayerName = "Player 1"

...

```
```
# macros.txt

...

[macro] Save %arg%
SLib.SaveFile(FileLocation_%arg%, %arg%)

...

```
For use automation type `Save PlayerName` to `SLib.SaveFile(FileLocation_PlayerName, PlayerName)`
