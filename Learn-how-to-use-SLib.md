> This page is updated for version 1.0.6

# **SLib complete setup guide for Godot projects.**

> [!IMPORTANT]
> Parameters in `%parameter_name%`, for use don't write `%`!

> [!NOTE]
> See [here](https://github.com/Subject-Team/SLib/wiki/Detailed-capabilities) for functions details.

## Step 1: Customization Default Parameters

In SLib functions, some parameters can be set by default, this feature means that you don't need to specify the desired parameter when using the function. When you do not specify a parameter with a default value, that parameter will use the value set in the SLib config, which can be accessed through the project settings.

To view and change the default parameters, Go to `Project > Project Settings > General > SLib` and open the `Defaults` dictionary, Here you can change the parameters you want.

## Step 2: File Manage By SLib

### Global File Location Manger (GFL)

SLib provides a few additional features for saving and loading your project files, one of these features is keeping the path of the files in a global environment with access through the UI. To use this feature:
1. Go to `Project > Project Settings > General`, turn `Advanced Settings` on and Scroll down to `SLib`, open the `File Locations` dictionary, here the saved paths will be displayed. Every project should have a `Log` key here where the log files are stored, you can change its value but **never delete it**.
2. In the `New Key` and `New Value` sections, by clicking on the pencil mark, set the key type and the value type to `String`.
3. Now write the name of your file path in the `New Key` section and specify its path in the `New Value` section. Finally click on `Add Key/Value Pair` option to add your file path, you can have any number of file path.
4. To use your file path, just use `SLib.file_path(%key%)`, this is the key you specified in the project settings. Now you can use this function instead of your filepath.

> [!TIP]
> We recommend that you use the corresponding variable name for your file path key that holds the file value, this way you can use SLib's advanced features in addition to increasing the readability of your code.

### File Path Converter In SLib

In Godot, files are addressed locally (`res://`&`user://`), sometimes we need to get their full path, SLib has a function to convert local addresses to global:

|Code|Macro|
|----|-----|
|`SLib.full_path(%local_path%)`|`full path %local_path%`|

### SLib File Manager With FileAccess

SLib has 3 modes for file management by FileAccess: Advanced Mode, Fast Mode & Simple Mode.

> [!TIP]
> 1. You don't need to use all the functions of this section, the priority is **Advanced Load**, **Advanced Save** and **Fast Backup**, and if you can use them, _skip the rest of the sections._
> 2. SLib allows you to save & load files from files in the shortest time, to use this feature you need two prerequisites: **Standard variable naming** & **Define file path with a key of the same name as the variable**. If you have done these two things, you can use **SLib Advanced Save & Load**.

> [!NOTE]
> All the cases are eventually automatically converted to simple mode and are just to make it easier and faster to write code.

> [!IMPORTANT]
> 1. **Fast Load** and **Simple Load** returns only the contents of the file, to store the contents of the file in a variable type the line, press the `right arrow` key on the keyboard, before `SLib.load_file...` add the variable name and the `=` sign.
> 2. If you are using "SLib **G**lobal **F**ile **L**ocations", you should use "GFL Mode" column.
> 3. If you aren't using [SLib **G**lobal **F**ile **L**ocations (GFL)](https://github.com/Subject-Team/SLib/wiki/Learn-how-to-use-SLib/_edit#global-file-location-manger), you can't use Advanced Mode!

|Managers|Descriptions|Use (Without GFL)|GFL Mode|
|--------|------------|-----------------|--------|
|**Advanced** Load|This will automatically load your variable from the corresponding file.|Only in GFL|`advance_load %variable_name%`
|**Advanced** Save|You can also use **SLib Advanced Save** if you set your filepath key to have the same name as its corresponding variable.|Only in GFL|`save %variable_name%`
||
|**Fast** Load|If you can't use Advanced Load, you can still use Fast Load, this feature eliminates the need to write the entire load code and is a bit faster from other ways.|Only in GFL|`load %file_path%`
|**Fast** Save|Fast Save will store your variable in the desired file|`save %variable% in %file_path%`|`save %variable% in %path_key% GFL`
|**Fast** Backup|Fast Backup creates a backup of the target file and saves it next to the original file with the default suffix specified in the project settings.|`backup %file_path%`|`backup %path_key% GFL`
||
|**Simple** Load|The simplest way to work with files is to call functions directly, which requires writing the entire code.|`SLib.load_file(%full_path%)`|`SLib.load_file(SLib.file_path(%path_key%))`
|**Simple** Save|Saves the variable to the target file, creating it if the file does not exist.|`SLib.save_file(%full_path%, %variable%)`|`SLib.save_file(SLib.file_path(%path_key%), %variable%)`
|**Simple** Backup|Creates a backup file like Fast Backup.|`SLib.backup_file(%full_path%)`|`SLib.backup_file(SLib.file_path(%path_key%))`

### SLib File Manager For Config Files

This system is created to work with config files (`.ini`).

> [!NOTE]
> Due to incomplete macros for this feature, only simple mode is supported and advanced and fast modes are not available.

> [!IMPORTANT]
> 1. **Load** returns only the contents of the file, to store the contents of the file in a variable type the line, press the `right arrow` key on the keyboard, before `SLib.load_config_file...` add the variable name and the `=` sign.
> 2. If you are using "SLib **G**lobal **F**ile **L**ocations", you should use "GFL Mode" column.
> 3. This file manager only for config files (`.ini`)!

|Manager|Descriptions|Use (Without GFL)|GFL Mode|
|-------|------------|-----------------|--------|
|Load|Use this method to load the content of a config file.|`SLib.load_config_file(%full_path%)`|`SLib.load_config_file(SLib.file_path(%path_key%))`
|Save|Saves the variable to the target file, creating it if the file does not exist.|`SLib.save_config_file(%full_path%, %variable%)`|`SLib.save_config_file(SLib.file_path(%path_key%), %variable%)`
|Backup|Creates a backup of the target file and saves it next to the original file with the default suffix specified in the project settings.|`SLib.backup_config_file(%full_path%)`|`SLib.backup_config_file(SLib.file_path(%path_key%))`

### SLib JSONFile System

> [!NOTE]
> Due to incomplete macros for this feature, only simple mode is supported and advanced and fast modes are not available.

> [!IMPORTANT]
> 1. **Load** returns only the contents of the file, to store the contents of the file in a variable type the line, press the `right arrow` key on the keyboard, before `SLib.load_json_file...` add the variable name and the `=` sign.
> 2. If you are using "SLib **G**lobal **F**ile **L**ocations", you should use "GFL Mode" column.
> 3. This file manager only for json files (`.json`)!

This system enables automatic communication with `.json` files.

|Manager|Descriptions|Use (Without GFL)|GFL Mode|
|-------|------------|-----------------|--------|
|Load|Use this method to load the content of a JSON file|`SLib.load_json_file(%full_path%)`|`SLib.load_json_file(SLib.file_path(%path_key%))`
|Save|Saves the variable to the target file, creating it if the file does not exist.|`SLib.save_json_file(%full_path%, %variable%)`|`SLib.save_json_file(SLib.file_path(%path_key%), %variable%)`
|Backup|Creates a backup of the target file and saves it next to the original file with the default suffix specified in the project settings.|`SLib.backup_json_file(%full_path%)`|`SLib.backup_json_file(SLib.file_path(%path_key%))`

### SLib ResourceFile System

> [!NOTE]
> Due to incomplete macros for this feature, only simple mode is supported and advanced and fast modes are not available.

> [!IMPORTANT]
> 1. **Load** returns only the contents of the file, to store the contents of the file in a variable type the line, press the `right arrow` key on the keyboard, before `SLib.load_resource_file...` add the variable name and the `=` sign.
> 2. If you are using "SLib **G**lobal **F**ile **L**ocations", you should use "GFL Mode" column.
> 3. This file manager only for resource files (`.tres`)!

This system allows you to load, save and backup `.tres` files.

|Manager|Descriptions|Use (Without GFL)|GFL Mode|
|-------|------------|-----------------|--------|
|Load|Use this method to load the content of a resource file|`SLib.load_resource_file(%full_path%)`|`SLib.load_resource_file(SLib.file_path(%path_key%))`
|Save|Saves the variable to the target file, creating it if the file does not exist.|`SLib.save_resource_file(%full_path%, %variable%)`|`SLib.save_resource_file(SLib.file_path(%path_key%), %variable%)`
|Backup|Creates a backup of the target file and saves it next to the original file with the default suffix specified in the project settings.|`SLib.backup_resource_file(%full_path%)`|`SLib.backup_resource_file(SLib.file_path(%path_key%))`

## Step 3: Manage Tweens By SLib

SLib provides functions for managing tweens.
|Function|Description|Macro (Recommended)|Normal Use|
|--------|-----------|-------------------|----------|
|Appear|This function shows an object and creates an animation to change its color.|`appear %object%`|`SLib.appear(%object%)`
|Disappear|This function creates an animation to make an object disappear by changing its color to transparent.|`disappear %object%`|`SLib.disappear(%object%)`

> [!NOTE]
> If you wrote your code before installing SLib, you should know that these functions replace `object.show()` and `object.hide()`, so we recommend that you replace them.

## Step 4: SLib Array Tools

### Patterned Sorter

In SLib you can sort arrays using a template array, this built-in feature is easily and quickly available.

Patterns are like simple arrays, except that each object can be used only once, if there are multiple identical objects in the pattern, the pattern automatically holds the first object, and the rest of its equivalents are deleted. You can define patterns as variables or constants (constant is recommended). To sort by pattern; Just pass the Scrambled Array and pattern and the program will return the sorted array.

|Macro (Recommended)|Normal Use|
|-------------------|----------|
|`sort %scramble_array% by %pattern%`|`SLib.patterned_sort(%scrambled_array% by %pattern%)`

### Unique Merger

This function combines two arrays and only adds items from the second array to the first if the first does not already have them.

Example:
```
var my_array1: Array = [1,2,3,4]
var my_array2: Array = [3,4,5,6]
var merged_array: Array = SLib.merge_unique(my_array1, my_array2)
print(merged_array) #prints [1,2,3,4,5,6]
```

> [!NOTE]
> This function only holds unique values, so if there is a duplicate in the first array, it will be removed.

> [!TIP]
> You can also use this function to make an array unique by merging it with `[]`:
> ```
> var my_array: Array = [1,2,3,3,5,2]
> my_array = SLib.merge_unique(my_array, [])
> print(my_array) #prints [1,2,3,5]
> ```

## Step 5: Manage Scenes with SLib

### Change Scene

Switching between scenes in SLib is much easier, just type the name of the scene to move to it and you don't need the scene save path and its extension.

|Formats|Uses|Macro (Recommended)|Normal Use|
|-------|----|-------------------|----------|
|Standard (Recommended)|Save the `.tres` files in the folder `res://Scene/` (the folder specified in the `ScenesFolder` parameter in the settings)|`go to scene %scene_name%` or `change scene %scene_name%` or `scene %scene_name%`|`SLib.change_scene(%scene_name%)`
|Root folder|Save the `.tscn` files in `res://`|`change scene %scene_name% in "/root"` or `SLib.change_scene(%scene_name%, "/root")`
|Custom folder|Choose the folder where you saved your scene|`change scene %scene_name% in %folder_name%` or `SLib.change_scene(%scene_name%, %folder_name%)`

> [!NOTE]
> In Custom folder format, You can also call nested folders, for example can set %folder_name% to: `Scenes/Old Files`

### Reload Scene

In SLib you can reload the scene just by writing reload:
```
reload
```
Or you can use the full function:
```
SLib.reload()
```

### Close Application

Closing the program in SLib is very fast:

`exit` or `close` or `quit`

Or you can use the full function:

`SLib.exit()`

You can also use a custom exit code:

`SLib.exit(3)`

## Step 6: Manage Nodes Using SLib

### Find Child By Class
SLib can find the first child of a given class,  does not find class_name declarations:

`find %class_name% in %parent_node%`

Or you can use the full function:

`SLib.find_child_of_class(%target_node%, %type_name%)`

You can also search for a child in Nod's Descendants:

`SLib.find_child_of_class(%target_node%, %type_name%, true)`

## Step 7: Save And Receive Logs With SLib

SLib creates a separate location for storing logs that allows you to manage them.

The log file will be saved in the location specified in the project settings.

|Function|Description|Macro (Recommended)|Normal Use|
|Save Logs|You can save anything as a log, which allows you to add new functionality to Godot's default logs.|`save log %log_value%`|`SLib.save_log(%log_value%)`
|See Logs|To view the logs, you can use the print() command or open them in Godot, because the log file is encrypted and readable only by Godot.|`get log`|`SLib.get_log()`

## Step 8: Using Project Settings With SLib

You can change or get set values ​​for your program with the help of project settings, SLib allows you to find the settings you want quickly.

|Function|Description|Macro (Recommended)|Normal Use|
|Get Project Settings|Gets and returns project settings|`get ps %target_setting_path%`|`SLib.get_project_setting(%target_setting_path%)`
|Change Project Settings|You can also change the project settings through the code|`set %value% for %target_setting_path% ps`|`SLib.set_project_setting(%target_setting_path%, %value%)`

## Step 9: Communication With Operating System Using SLib

### Open Files, Web Pages And Send Emails

SLib allows you to access File Explorer, open web pages in a browser, or send an email to a specific email account using just one line.

|Function|Macro (Recommended)|Normal Use|
|Open files in File Explorer|`open %file_path%`|`SLib.os_open(%file_path%)`
|Open web pages in browser|`open %url%`|`SLib.os_open(%url%)`
|Send an email to a specific account|`open "mailto:%target_email_account%"`|`SLib.os_open("mailto:%target_email_account%")`

> [!IMPORTANT]
> 1. Open files in File Explorer only works with globalized path, Use `SLib.full_oath(%file_path%)` to convert a `res://` or `user://` path into a system path for use with this method.
> 2. Use `String.uri_encode()` to encode characters within URLs in a URL-safe, portable way. This is especially required for line breaks. Otherwise, function may not work correctly in a project exported to the Web platform. 

> [!NOTE]
> This method is implemented on Android, iOS, Web, Linux, macOS and Windows.

## Step 10: Pause Manage By SLib

SLib can auto change get_tree().paused, if true, the SceneTree is paused. Doing so will have the following behavior:

- 2D and 3D physics will be stopped. This includes signals and collision detection. 

- Node._process(), Node._physics_process() and Node._input() will not be called anymore in nodes.

To automatically change the pause state:

`change pause` or `SLib.change_pause()`

|Function|Use|
|--------|---|
|Pause|`pause` or `pause = true` or `SLib.change_pause(true)`
|Unpause|`unpause` or `pause = false` or `SLib.change_pause(false)`

## Step 11: SLib Dictionary Tools

### Reverse key and value

SLib has a function that reverses the key-value pairs in a dictionary:

`reverse dict %target_dictonary%`

Or you can use the full function:

`SLib.reverse_dict(%target_dictionary%)`

> [!NOTE]
> This function only returns the inverted dictionary, and to apply the change to the target dictionary, you must use `%target_dictionary% = ` at the beginning of it!

## Step 12: Work With Alerts, Errors and Warnings

|Function|Description|Macro (Recommended)|Normal Use|
|--------|-----------|-------------------|----------|
|Alert|SLib has a system that displays a modal dialog box using the host OS's facilities with alert text and title.If you do not select a value for alert title, SLib will use the default value set in the project settings.|`alert %alert_text%` or `alert %alert_text% %alert_title%`|`SLib.send_alert(%alert_text%)` or `SLib.send_alert(%alert_text%, %alert_title%)`
|Custom Errors For Debugger|SLib allows you to easily send an error to the editor.If you do not select a value for error text, SLib will use the default value set in the project settings.If you do not select a value for error sender, SLib will use the "Debugger".|`error` or `error %error_text%` or `error %error_text% from %error_sender%`|`SLib.send_error()` or `SLib.send_error(%error_text%)` or `SLib.send_error(%error_text%, %error_sender%)`
|Custom Warnings For Debugger|SLib allows you to easily send a warning to the editor.If you do not select a value for warning text, SLib will use the default value set in the project settings.If you do not select a value for warning sender, SLib will use the "Debugger".|`warning` or `warning %warning_text%` or `warning %warning_text% from %warning_sender%`|`SLib.send_warnign()` or `SLib.send_warning(%warning_text%)` or `SLib.send_warning(%warning_text%, %warning_sender%)`

## Step 13: Delay Support & Asynchronous Programming By SLib

SLib makes it easier for you to create delays in your program and the asynchronous programming process because it provides a faster way to use it:

`wait %delay_time%`

Or you can use the full function:

`await SLib.wait(%delay_time%)`

> [!NOTE]
> You must write `await` at the beginning of this line for it to work!

## Step 14: SLib Time Based Smooth Interpolation

For time-based smooth interpolation there is a frame-dependant function in SLib:

`exp_decay %float_1% %float_2% %decay% %delta%`

Or you can use the full function:

`SLib.exp_decay(%float_1%, %float_2%, %decay%, %delta%)`

> [!TIP]
> Set `decay` to 1-25 for a good range of values

## Step 15: SLib Ray Cast

SLib can cast a ray and return the raycast result:

`cast ray %from% %to% %exclude% %world%` or `SLib.cast_ray_between_points(%from%, %to%, %exclude%, %world%)`

Example usage:
```
var start_pos = player.global_transform.origin
var end_pos = target.global_transform.origin
var exclude = [self, player]
var world = get_world_3d()
var result = SLib.cast_ray_between_points(start_pos, end_pos, exclude, world)
if result.size() != 0:
  print("Ray hit: ", result.collider)
else:
  print("No collision detected.")
```

## Step 16: IP Manage In SLib

SLib can find the local IP address of the operating system:

`get ip` or `SLib.get_local_ip()`

## Step 17: The End!

You've learned how to use SLib, now you're ready to make the most of it.

Also, if you are interested in participating in the project, [see this section](https://github.com/Subject-Team/SLib/edit/1.0.4/README.md#contribute).
