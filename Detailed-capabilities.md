> This page is updated for version 1.0.4

> [!NOTE]
> Fast use need activate [Automation](https://github.com/Subject-Team/SLib/wiki/Automation).

> [!NOTE]
> Parameters in `%parameter_name%`, for use don't write `%`!

## Appear

**Fast use:** `Appear %object%`

**Call:** `SLib.Appear(%object%)`

**Parameters:**

`Object: Variant #target object`

**Return:** `void`

**Docs:**

This function shows an object and creates an animation to change its color.

**Long code:**
```
%object%.show() 
create_tween().tween_property(%object%, "modulate", Color.WHITE, 1.0)
```

## Backup File

**Fast Use:** `Backup %file_path%`

**Call:** `SLib.BackupFile(%file_path%)` or `SLib.BackupFile(%file_path%, %suffix%)`

**Parameters:**

`Location: String #target file location`

`Suffix: String = "Backup" #suffix for backup file`

**Return:** `void`

**Docs:**

Backup function create a new file with `%main_file_name%-%suffix%` in main file location, if you doesn't select a custom suffix, `-Backup` append to file name.

> [!NOTE]
> If the file doesn't exist, it will send an error to the console like this: `SLib.gd:x @ SendError(): BackupFile(): Can't load from -->file_location<--, file not exists!`

**Long code:**
```
var file = FileAccess.open(%file_path%,FileAccess.READ)
var data = file.get_var()
var Backup_Location = %file_path%.get_basename() + "-" + %suffix% + "." + %file_path%.get_extension()
var backup = FileAccess.open(Backup_Location,FileAccess.WRITE)
backup.store_var(data)
file.close()
backup.close()
```

## Custom Sort

**Fast Use:** `Sort %array% by %pattern%`

**Call:** `SLib.CustomSort(%array%, %pattern%)`

**Parameters:**

`ScrambledArray: Array #target array for sort`

`Pattern: Array #pattern array`

**Return:** `Array`

**Docs:**

Sorts the array based on the sorter, eg:
```
var Scrambled = ["5", "A", "10", "K", "J", "Q", "3"]
var Pattern = ["A", "2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K"]

var Sorted = SLib.CustomSort(Scrambled, Pattern) #-> ["A", "3", "5", "10", "J", "Q", "K"] 
```

**Long code:**
```
UserPattern = %pattern%
%array%.sort_custom(_sorter)
return %array%

func _sorter(a, b):
	if UserPattern.find(a) < UserPattern.find(b):
		return true
	return false
```

## Disappear

**Fast Use:** `Disappear %object%`

**Call:** `SLib.Disappear(%object%)`

**Parameters:**

`Object: Variant #target object`

**Return:** `void`

**Docs:**

This function creates an animation to make an object disappear by changing its color to transparent.

**Long code:**
```
var tween = create_tween()
tween.tween_property(%object%, "modulate", Color.TRANSPARENT, 1.0)
tween.finished.connect(func(): %object%.hide())
```

## Exit, Close, Quit

**Fast Use:** `Exit` or `Close`

**Call:** `SLib.Exit()` or `SLib.Exit(%exit_code%)`

**Parameters:**

`ExitCode: int = 0 #exit status code`

**Return:** `void`

**Docs:**

This function closes the program and also uses the optional exit code, added for code readability.

**Long code:**
```
get_tree().quit(%exit_code%)
```

## Find Child Of Class

**Fast Use:** `Find %child_type% Child in %parent%`

**Call:** `SLib.FindChildOfClass(%parent%, %child_type%)` or `SLib.FindChildOfClass(%parent%, %child_type%, %descendants%)`

**Parameters:**

`TargetNode: Node #target node (parent)`

`TypeName: StringName #target node type (child)`

`Descendants: bool = false`

**Return:** `Node`

**Docs:**

Finds the first child of a given class, does not find class_name declarations.

> [!IMPORTANT]
> This function is experimental!

**Long code:**
```
for Child in TargetNode.get_children():
	if Child.is_class(TypeName):
		return Child
	elif Descendants:
		var Found: Node = FindChildOfClass(Child, TypeName, Descendants)
		if Found:
			return Found
return null
```

## Full Path

**Fast Use:** `FPath %path%`

**Call:** `SLib.FullPath(%path%)`

**Parameters:**

`Path: String #file path with res:// or user://`

**Return:** `String`

**Docs:**

Returns the absolute, native OS path corresponding to the localized path (starting with `res://` or `user://`). The returned path will vary depending on the operating system and user preferences. See [File paths in Godot projects](https://docs.godotengine.org/en/4.2/tutorials/io/data_paths.html) to see what those paths convert to.

**Long code:**
```
if Path[0] == "u":
	return ProjectSettings.globalize_path(Path)
else:
	var path = Path
	if OS.has_feature("editor"):
		path = ProjectSettings.globalize_path(Path)
	else:
		path = path.erase(0,6)
		path = OS.get_executable_path().get_base_dir().path_join(path)
	return path
```

## Get Log

**Fast Use:** `GetLog`

**Call:** `SLib.GetLog()`

**Parameters:**

`---`

**Return:** `Variant`

**Docs:**

Return saved log.

**Long code:**
```
if FileAccess.file_exists(SLibSettings.FileLocation_Log):
	var file = FileAccess.open(SLibSettings.FileLocation_Log,FileAccess.READ)
	var data = file.get_var()
	file.close()
	return data
```

## Get File Location

**Fast Use:** `%name% Location`

**Call:** `SLib.GetPath(%name%)`

**Parameters:**

`Key: String #target file location's key`

**Return:** `String`

**Docs:**

Return global file locations by key.

**Long code:**
```
return FileLocations[Key]
```

## Get Project Setting

**Fast Use:** `GetPS %ps_path%`

**Call:** `SLib.GetProjectSetting(%ps_path%)`

**Parameters:**

`Path: String #target project setting path`

**Return:** `Variant`

**Docs:**

This function returns the variable stored in the desired property, its use is as follows:
```
MyVar = SLib.GetPrjectSetting("application/config/windows_native_icon")
```

**Long code:**
```
return ProjectSettings.get_setting(Path)
```

## Change Scene

**Fast Use:** `GoScene %name%`

**Call:** `SLib.GoToScene(%name%)` or `SLib.GoToScene(%name%, %folder%)`

**Parameters:**

`SceneName: String #target scene name`

`folder: String = Defaults["ScenesFolder"] #intermediate folders between scene and res://`

**Return:** `void`

**Docs:**

You can use this function to transition between scenes, this increases code readability and helps you understand which scene in the target.

**1- Standard format (Recommended):**

If you save your `.tscn` files in the `res://Scene/` path (The folder you selected in `Project > Project Settings > SLib > Defaults > ScenesFolder`), just put the target file name:
```
SLib.GoToScene("Game")
```
The code above works exactly like the code below:
```
get_tree.change_scene_to_file("res://Scene/Game.tscn")
```
**2- Root folder:**

If you save `.tscn` files in `res://`, use the Folder parameter and set it to `/root`:
```
SLib.GoToScene("Game", "/root")
```
This code replaces the following code:
```
get_tree.change_scene_to_file("res://Game.tscn")
```
**3- Custom folder:**

You can also choose the folder where you saved your scene:
```
SLib.GoToScene("Game", "My Scenes")
```
In this way, the following code will be executed:
```
get_tree.change_scene_to_file("res://My Scenes/Game.tscn")
```
> [!NOTE]
> You can also call nested folders, for example: `Scenes/Old Files`

**Long code:**
```
if Folder == "/root":
	get_tree().change_scene_to_file("res://" + SceneName + ".tscn")
else:
	get_tree().change_scene_to_file("res://" + Folder + "/" + SceneName + ".tscn")
```

## Load File

**Fast Use:** `Load %path%`

**Call:** `SLib.LoadFile(%path%)`

**Parameters:**

`Location: String #target file path`

**Return:** `Variant`

**Docs:**

This function returns the content stored in the file, you can use it for all file created by your godot application.
> [!NOTE]
> If the file doesn't exist, it will send an error to the console like this: `SLib.gd:x @ SendError(): LoadFile(): Can't load from -->file_location<--, file not exists!`

**Long code:**
```
if FileAccess.file_exists(Location):
	var file = FileAccess.open(Location,FileAccess.READ)
	var data = file.get_var()
	file.close()
	return data
```
