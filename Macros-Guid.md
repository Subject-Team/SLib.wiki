> [!NOTE]
> This page contains the contents of the macros and serves as both a guide and a source for the plugin's macro files.

## appear

- `appear %object%` > `SLib.appear(%object%)`

## backup_file

- `backup %location%` > `SLib.backup_file(%location%)`
- `backup %location% %type%` > `SLib.backup_file(%location%, %type%)`
- `backup %location% %type% %suffix%` > `SLib.backup_file(%location%, %type%, %suffix%)`
- `backup %location% %type% %suffix% %config%` > `SLib.backup_file(%location%, %type%, %suffix%, %config%)`

## cast_ray_between_points

- `cast ray %from% %to% %exclude% %wrold%` > `SLib.cast_ray_between_points(%from%, %to%, %exclude%, %world%)`
- `cast ray from %from% to %to% in %world% exclude %exclude%` > `SLib.cast_ray_between_points(%from%, %to%, %exclude%, %world%)`

## change_pause

- `pause game` > `SLib.change_pause(true)`
- `unpause game` > `SLib.change_pause(false)`
- `change pause` > `SLib.change_pause()`

## change_scene

- `change scene to %name%` > `SLib.change_scene(%name%)`
- `change scene to %name% in %folder%` > `SLib.change_scene(%name%, %folder%)`

## disappear

- `disappear %object%` > `SLib.disappear(%object%)`

## exit

- `close` > `SLib.exit()`
- `exit` > `SLib.exit()`
- `quit` > `SLib.exit()`

## exp_decay



## find_child_of_class
## free_all_children
## get_file_path
## get_local_ip
## get_log
## get_project_setting
## globalize_path
## is_word_ok
## load_file
## localize_path
## merge_unique
## os_open
## patterned_sort
## reload
## reverse_dict
## save_file
## save_log
## send_alert
## send_error
## send_warning
## set_file_path
## set_project_setting
## stringify_array
## wait