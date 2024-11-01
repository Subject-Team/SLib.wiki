> This page is updated for version 1.0.7

This page guides you to automate the use of SLib.

> [!NOTE]
> The SLib automation is a bit outdated, which is why it doesn't cover all the features.

### Prerequisites:
- Install and activate SLib Plugin

### Step 1: Install GDScriptMacros for the project

Click on AssetLib and search for Macros and install GDScriptMacros on project.

Go to Project > Project Settings > Plugins and enable GDScriptMacros.

### Step 2: Optimize GDScriptMacros for SLib

Replace the file `res://addons/GDScriptMacros/macros.txt` with the `macros.txt` file specific to SLib. [Download from releases](https://github.com/Subject-Team/SLib/releases)

Save file and reload project. (Use `Project > Reload Current Project`)

### Step 3: Test automation

Open a GDScript file and type `save "SLib" in "res://SLibTest.Save"` and press enter to run automation!

#### Default macros

`appear %object%` to `SLib.appear(%object%)`

`backup %file%` to `SLib.backup_file(%file%)`

`backup %file% GFL` to `SLib.backup_file(SLib.get_path(%file%))`

`cast ray %from% %to% %exclude% %world%` to `SLib.cast_ray_between_points(%from%, %to%, %exclude%, %world%)`

`sort %array% by %pattern%` to `SLib.patterned_sort(%array%, %pattern%)`

`disappear %object%` to `SLib.disappear(%object%)`

`exit` or `close` or `quit` to `SLib.exit()`

`exp decay %a% %b% %decay% %delta% ` to `SLib.exp_decay(%a%, %b%, %decay%, %delta%)`

`file %file_name%` to `SLib.file_path(%file_name%)`

`find %child_type% in %parent%` to `SLib.find_child_of_class(%parent%, %child_type%)`

`full path %path%` to `SLib.full_path(%path%)`

`get ip` to `SLib.get_local_ip()`

`get_log` to `SLib.get_log()`

`get ps %ps_path%` to `SLib.get_project_setting(%ps_path%)`

`go to scene %name%` to `SLib.change_scene(%name%)`

`change scene %name%` to `SLib.change_scene(%name%)`

`scene %name%` to `SLib.change_scene(%name%)`

`go to scene %name% in %folder%` to `SLib.change_scene(%name%, %folder%)`

`change scene %name% in %folder%` to `SLib.change_scene(%name%, %folder%)`

`scene %name% in %folder%` to `SLib.change_scene(%name%, %folder%)`

`load %path%` to `SLib.load_file(%path%)`

`advanced_load %variable%` to `%variable% = SLib.load_file(SLib.file_path("%variable%"))`

`merge %array1% and %array2%` to `SLib.merge_unique(%array1%, %array2%)`

`open %uri%` to `SLib.os_open(%uri%)`

`change pause` to `SLib.change_pause()`

`pause` to `SLib.change_pause(true)`

`unpause` to `SLib.change_pause(false)`

`pause = %arg%` to `SLib.change_pause(%arg%)`

`reload` to `SLib.reload()`

`reverse dict %dict%` to `SLib.reverse_dict(%dict%)`

`save %var% in %path%` to `SLib.save_file(%path%, %var%)`

`save %var% in %path% GFL` to `SLib.save_file(SLib.file_path(%path%), %var%)`

`save %var%` to `SLib.save_file(SLib.file_path("%var%"), %var%)`

`save log %log%` to `SLib.save_log(%log%)`

`alert %text%` to `SLib.send_alert(%text%)`

`alert %text% %title%` to `SLib.send_alert(%text%, %title%)`

`error` to `SLib.send_error()`

`error %error%` to `SLib.send_error(%error%)`

`error %error% from %from%` to `SLib.send_error(%error%, %from%)`

`warning` to `SLib.send_warning()`

`warning %warning%` to `SLib.send_warning(%warning%)`

`warning %warning% from %from%` to `SLib.send_warning(%warning%, %from%)`

`set %var% for %path% ps` to `SLib.set_project_setting(%path%, %var%)`

`wait %time%` to `await SLib.wait(%time%)`

### Step 4: Personalization automation (optional)

If you want to customize the macros, use this text:

in Godot's Script Editor write a macro and execute it by moving your caret cursor off the line. Press Enter or Right-arrow-key to do this easily without having code completion interfere. Keep in mind if the macro has arguments then you need to match the same number of words for it to execute. Lines that begin with [macro] determine what you must write inside of Godot for the macro to execute (excluding the "[macro]" prefix) Subsequent lines after the [macro] line determine the resulting text that is placed upon executing the macro. This includes blank lines too. In the [macro] line, subsequent words (encased in % if you want) determine the arguments for replacement words in the resulting text. For example; if the macro is "[macro] test %argument57%" but in Godot you write "test hello", all occurences of the resulting text's %argument57% will be replaced with "hello".
