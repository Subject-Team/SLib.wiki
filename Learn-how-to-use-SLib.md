> This page is updated for version 1.0.4

SLib complete setup guide for Godot projects.

> [!NOTE]
> Parameters in `%parameter_name%`, for use don't write `%`!

> [!TIP]
> See [here](https://github.com/Subject-Team/SLib/wiki/Detailed-capabilities) for functions details.

## Step 1: Customization Default Parameters

In SLib functions, some parameters can be set by default, this feature means that you don't need to specify the desired parameter when using the function.

When you do not specify a parameter with a default value, that parameter will use the value set in the SLib config, which can be accessed through the project settings.

To view and change the default parameters:

Go to `Project > Project Settings > General > SLib` and open the `Defaults` dictionary.

Here you can change the parameters you want.

## Step 2: File Manage By SLib

### Global File Location Manger

SLib provides a few additional features for saving and loading your project files, one of these features is keeping the path of the files in a global environment with access through the UI.

To use this feature:

Go to `Project > Project Settings > General` and search for `SLib/`, open the `File Locations` dictionary, here the saved paths will be displayed.

Every project should have a `Log` key here where the log files are stored, you can change its value but **never delete it**.

In the `New Key` and `New Value` sections, by clicking on the pencil mark, set the key type and the value type to `String`.

Now write the name of your file path in the `New Key` section and specify its path in the `New Value` section.

Finally click on `Add Key/Value Pair` option to add your file path, you can have any number of file path.

To use your file path, just use `SLib.GetPath(%key%)`, this is the key you specified in the project settings. Now you can use this function instead of your filepath.

We recommend that you use the corresponding variable name for your file path key that holds the file value, this way you can use SLib's advanced features in addition to increasing the readability of your code.

### File Path Converter In SLib

In Godot, files are addressed locally, sometimes we need to get their full path, SLib has a function to convert local addresses to global:

`FPath %local_path%`

Or you can use the full function:

`SLib.FullPath(%local_path%)`

### SLib File Communication System

> [!TIP]
> You don't need to use all the functions of this section, the priority is **Advanced Load**, **Advanced Save** and **Fast Backup**, and if you can use them, _skip the rest of the sections._

> [!NOTE]
> All the cases are eventually automatically converted to simple mode and are just to make it easier and faster to write code.

#### Advanced Load

SLib allows you to get your variables from files in the shortest time, to use this feature you need two more prerequisites:
- Standard variable naming
- Define file path with a key of the same name as the variable

If you have done these two things, you can use **SLib Advanced Load** like this:

`AdvanceLoad %variable_name%`

This will automatically load your variable from the corresponding file.

#### Advanced Save

You can also use **SLib Advanced Save** if you set your filepath key to have the same name as its corresponding variable, this line shows how to use it:

`Save %variable_name%`

#### Fast Load

If you can't use Advanced Load, you can still use Fast Load, this feature eliminates the need to write the entire load code and is a bit faster:

`Load %file_path%`

> [!NOTE]
> This line returns only the contents of the file, to store the contents of the file in a variable type the line, press the `right arrow` key on the keyboard, before `SLib.LoadFile...` add the variable name and the `=` sign.

#### Fast Save

`Save %variable% in %full_path%`

This property will store your variable in the desired file, but if you are using SLib Global File Locations you should use it like this:

`Save %variable% in %path_key% GFL`

#### Fast Backup

Fast Backup creates a backup of the target file and saves it next to the original file with the default suffix specified in the project settings.

`Backup %full_path%`

If you are using SLib Global File Locations:

`Backup %path_key% GFL`

#### Simple Load

The simplest way to work with files is to call functions directly, which requires writing the entire code:

`SLib.LoadFile(%full_path%)` or `SLib.LoadFile(SLib.GetPath(%path_key%))`

> [!NOTE]
> This line returns only the contents of the file, to store the contents of the file in a variable type the line, before `SLib.LoadFile...` add the variable name and the `=` sign.

#### Simple Save

Saves the variable to the target file, creating it if the file does not exist.

`SLib.SaveFile(%full_path%, %variable%)` or `SLib.SaveFile(SLib.GetPath(%path_key%), %variable%)`

#### Simple Backup

Creates a backup file like Fast Backup.

`SLib.BackupFile(%full_path%)` or `SLib.BackupFile(SLib.GetPath(%path_key%))`

## Step 3: Manage Tweens By SLib

SLib provides functions for managing tweens:
- Appear
  This function shows an object and creates an animation to change its color.
  To use it: `Appear %object%`
- DisAppear
  This function creates an animation to make an object disappear by changing its color to transparent.
  To use it: `Disappear %object%`

If you wrote your code before installing SLib, you should know that these functions replace `object.show()` and `object.hide()`, so we recommend that you replace them.

## Step 4: SLib Array Tools

### Patterned Sorter

In SLib you can sort arrays using a template array, this built-in feature is easily and quickly available.

Patterns are like simple arrays, except that each object can be used only once, if there are multiple identical objects in the pattern, the pattern automatically holds the first object, and the rest of its equivalents are deleted. You can define patterns as variables or constants (constant is recommended).

To sort by pattern; Just pass the Scrambled Array and pattern and the program will return the sorted array.

`Sort %scramble_array% by %pattern%`

Or you can use the full function:

`SLib.CustomSort(%scrambled_array% by %pattern%)`

### Unique Merger

This function combines two arrays and only adds items from the second array to the first if the first does not already have them.

Example:
```
var myarray1: Array = [1,2,3,4]
var myarray2: Array = [3,4,5,6]
var merged_array: Array = SLib.MergeUnique(myarray1,myarray2)
print(merged_array) #prints [1,2,3,4,5,6]
```

> [!NOTE]
> This function only holds unique values, so if there is a duplicate in the first array, it will be removed.

> [!TIP]
> You can also use this function to make an array unique by merging it with `[]`.

## Step 5: Manage Scenes with SLib

### Change Scene

Switching between scenes in SLib is much easier, just type the name of the scene to move to it and you don't need the scene save path and its extension.

#### 1- Standard format (Recommended)

If you save your `.tscn` files in the `res://Scene/` path (The folder you selected in `Project > Project Settings > SLib > Defaults > ScenesFolder`), just put the target file name:

`GoScene %scene_name%`

Or you can use the full function:

`SLib.GoToScene(%scene_name%)`

#### 2- Root folder

If you save `.tscn` files in `res://`, use the Folder parameter and set it to `/root`:

`GoScene %scene_name% in "/root"` or `SLib.GoToScene(%scene_name%, "/root")`

#### 3- Custom folder

You can also choose the folder where you saved your scene:

`GoScene %scene_name% in %folder_name%` or `SLib.GoToScene(%scene_name%, %folder_name%)`

You can also call nested folders, for example can set %folder_name% to: `Scenes/Old Files`

### Reload Scene

In SLib you can reload the scene just by writing Reload:

`Reload`

Or you can use the full function:

`SLib.Reload()`

### Close Application

Closing the program in SLib is very fast:

`Exit` or `Close` or `Quit`

Or you can use the full function:

`SLib.Exit()`

You can also use a custom exit code:

`SLib.Exit(3)`

## Step 6: Manage Nodes Using SLib

### Find Child By Class
SLib can find the first child of a given class,  does not find class_name declarations:

`Find %class_name% Child in %parent_node%`

Or you can use the full function:

`SLib.FindChildOfClass(%target_node%, %type_name%)`

You can also search for a child in Nod's Descendants:

`SLib.FindChildOfClass(%target_node%, %type_name%, true)`

## Step 7: Save And Receive Logs With SLib

SLib creates a separate location for storing logs that allows you to manage them.

The log file will be saved in the location specified in the project settings.

### Save Logs

You can save anything as a log, which allows you to add new functionality to Godot's default logs.

`Save Log %log_value%` or `SLib.SaveLog(%log_value%)`

### See Logs

To view the logs, you can use the print() command or open them in Godot, because the log file is encrypted and readable only by Godot.

`GetLog` or `SLib.GetLog()` return saved log.

## Step 8: Using Project Settings With SLib

You can change or get set values ​​for your program with the help of project settings, SLib allows you to find the settings you want quickly.

### Get Project Settings

Getting project settings in SLib is done like this:

`GetPS %target_setting_path%`

Or you can use the full function:

`SLib.GetProjectSetting(%target_setting_path%)`

### Change Project Settings

You can also change the project settings through the code:

`Set %value% for %target_setting_path% PS`

Or you can use the full function:

`SLib.SetProjectSetting(%target_setting_path%, %value%`

## Step 9: Communication With Operating System Using SLib

### Open Files, Web Pages And Send Emails

SLib allows you to access File Explorer, open web pages in a browser, or send an email to a specific email account using just one line.

To open files in File Explorer:
`Open %file_path%`

To open web pages in a browser:
`Open %url%`

To send an email to a specific account:

`Open "mailto:%target_email_account%"`

Full function:

`SLib.OSOpen(%uri%)`

> [!IMPORTANT]
> Open files in File Explorer only works with globalized path, Use `SLib.FullPath(%file_path%)` to convert a `res://` or `user://` path into a system path for use with this method.

> [!NOTE]
> Use `String.uri_encode()` to encode characters within URLs in a URL-safe, portable way. This is especially required for line breaks. Otherwise, function may not work correctly in a project exported to the Web platform. 

> [!TIP]
> This method is implemented on Android, iOS, Web, Linux, macOS and Windows.

## Step 10: Pause Manage By SLib

SLib can auto change get_tree().paused, if true, the SceneTree is paused. Doing so will have the following behavior:

- 2D and 3D physics will be stopped. This includes signals and collision detection. 

- Node._process(), Node._physics_process() and Node._input() will not be called anymore in nodes.

To automatically change the pause state:

`Change Pause` or `SLib.PauseChange()`

To pause:

`Pause` or `Pause = true` or `SLib.ChangePause(true)`

To unpause:

`Unpause` or `Pause = false` or `SLib.ChangePause(false)`

## Step 11: SLib Dictionary Tools

### Reverse key and value

SLib has a function that reverses the key-value pairs in a dictionary:

`RDict %target_dictonary%`

Or you can use the full function:

`SLib.ReverseDict(%target_dictionary%)`

> [!NOTE]
> This function only returns the inverted dictionary, and to apply the change to the target dictionary, you must use `%target_dictionary% = ` at the beginning of it!

## Step 12: Work With Alerts, Errors and Warnings

### SLib Alert System

SLib has a system that displays a modal dialog box using the host OS' facilities with alert text and title:

`Alert %alert_text%` or `Alert %alert_text% %alert_title%`

Or you can use the full function:

`SLib.SendAlert(%alert_text%)` or `SLib.SendAlert(%alert_text%, %alert_title%)`

If you do not select a value for alert title, SLib will use the default value set in the project settings.

### SLib Custom Errors For Debugger

SLib allows you to easily send an error to the editor:

`Error` or `Error %error_text%` or `Error %error_text% from %error_sender%`

Or you can use the full function:

`SLib.SendError()` or `SLib.SendError(%error_text%)` or `SLib.SendError(%error_text%, %error_sender%)`

If you do not select a value for error text, SLib will use the default value set in the project settings.

If you do not select a value for error sender, SLib will use the "Debugger".

### SLib Custom Warnings For Debugger

SLib allows you to easily send a warning to the editor:

`Warning` or `Warning %warning_text%` or `Warning %warning_text% from %warning_sender%`

Or you can use the full function:

`SLib.SendWarnign()` or `SLib.SendWarning(%warning_text%)` or `SLib.SendWarning(%warning_text%, %warning_sender%)`

If you do not select a value for warning text, SLib will use the default value set in the project settings.

If you do not select a value for warning sender, SLib will use the "Debugger".

## Step 13: Delay Support & Asynchronous Programming By SLib

SLib makes it easier for you to create delays in your program and the asynchronous programming process because it provides a faster way to use it:

`Wait %delay_time%`

Or you can use the full function:

`await SLib.Wait(%delay_time%)`

> [!NOTE]
> You must write `await` at the beginning of this line for it to work!

## Step 14: SLib Time Based Smooth Interpolation

For time-based smooth interpolation there is a frame-dependant function in SLib:

`expDecay %float_1% %float_2% %decay% %delta%`

Or you can use the full function:

`SLib.expDecay(%float_1%, %float_2%, %decay%, %delta%)`

> [!TIP]
> Set `Decay` to 1-25 for a good range of values


## Step 15: The End!

You've learned how to use SLib, now you're ready to make the most of it.

Also, if you are interested in participating in the project, [see this section](https://github.com/Subject-Team/SLib/edit/1.0.4/README.md#contribute).
