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
