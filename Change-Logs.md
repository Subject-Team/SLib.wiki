> [!TIP]
> |Symbol|Concept         |-|Symbol|Concept         |
> |------|----------------|-|------|----------------|
> |(F)   |Function        |-|(P)   |Parameter       |
> |(M)   |Macro(Removed)  |-|(Fi)  |File            |
> |(V)   |Global Variable |-|(PV)  |Private Variable|
> |(W)   |Warning         |-|(E)   |Error           |
> |(PF)  |Private Function|-|(A)   |Animation       |

# [1.1.0](https://github.com/Subject-Team/SLib/releases/tag/1.1.0-S)
## New
- Boot splash picture
- (Fi)res://Demo.gd
- (Fi)ree://Demo.tscn
- (Fi)res://addons/SLib/SLib.png
- (F)set_file_path
- (F)localize_path
- Add (Fi)res://addons/SLib/SLibConfig.gd class_name: SLibPlugin
- Error handling for (F)save_log
- Check directory and file before load data in (F)load_file, send error if dir and/or file is not exists and return default value
- Auto-check data type in (F)load_file
- Default Value for (P)type in (F)backup_file
- `SLibPlugin` class for plugin script
- SLib Advanced file managament system (SLib AFMS)
- SLib Animation system
- (A)fade_in
- (A)fade_out
- (A)scale
- (A)rotate
- (A)move
- (A)change_opacity
- (V)Errors
## Edit
- ~~(P)type_name~~ to (P)target_class in (F)find_child_of_class
- Error and warning formating
- ~~(F)file_path~~ to (F)get_file_path
- ~~(F)full_path~~ to (F)globalize_path
- ~~(V)defaults~~ to (PV)_defaluts
- ~~(V)file_locations~~ to (PV)_file_locations
- ~~(F)stringify~~ to (F)stringify_array
- Change seperator in (P)config from `,` to `/` in (F)save_file and (F)load_file (also (F)backup_file)
## Update
- Update project repo to Godot 4.3
- Automatic modify for local path in (F)os_open
- GFL system logic
- Tween (Animations) type controls
- Use lambda function for (F)patterned_sort
- (F)change_pause error handling
- Error handling in (F)save_file
- Default value for (P)type in (F)load_file (For JSON, Config and Resource files)
- Use `TYPE_BOOL` instead `1` in (F)change_pause
- Use internal function for globalizing paths
- Remove TYPE_NIL from save_file and move it to Other types section (It has no special effect, it is simply done to improve the code structure)
- Security docs
- Recursive mode for (F)save_file automated directory creating
- Library debugging system
## Remove
- (F)save_config_file
- (F)load_config_file
- (F)backup_config_file
- (F)save_json_file
- (F)load_json_file
- (F)backup_json_file
- (F)save_resource_file
- (F)load_resource_file
- (F)backup_resource_file
- (PV)_user_pattern
- (PF)_sorter
- (M)All
- Done [#56](https://github.com/Subject-Team/SLib/issues/56)
## Documentation
### New
- Library icon
### Edit 
- Lists
- Note, Tip & ... formating
- Align text and icon
### Update
- All
### Bug Fix
- Fix links
## Bug Fix
- (W)int_as_enum_without_cast in (F)get_local_ip
- set key for config files in (F)save_file, (F)load_file and (F)backup_file
- Fix [#51](https://github.com/Subject-Team/SLib/issues/51) (Note: Reverted for use SLib AFMS)
- Fix [#31](https://github.com/Subject-Team/SLib/issues/31)
- Fix [#52](https://github.com/Subject-Team/SLib/issues/52)
- Fix remained changes in [af154fb](https://github.com/Subject-Team/SLib/commit/af154fb2bd57b3882e551d965fae95520b50d46d)
- Fix (F)globalize_path call in (F)os_open
- Fix logic bugs in (F)load_file
- Fix (A)fade_in bug
- Fix relative animations logic
- Fix access to key in loading config files
## Other
- ~~file_update [#32](https://github.com/Subject-Team/SLib/pull/32)~~ (Note: Replaced by "SLib AFMS")
- More type hints

# [1.0.7](https://github.com/Subject-Team/SLib/releases/tag/1.0.7-S)
## New
- (F)free_all_children
- (F)stringify
## Edit
- Region order
- Main script class name
## Update
## Remove
## Documentation
## Bug Fix
## Other

# [1.0.6](https://github.com/Subject-Team/SLib/releases/tag/1.0.6-S)
## New
- Automatic addition and removal of autoload
- (F)is_word_ok
- (F)save_config_file
- (F)load_config_file
- (F)backup_config_file
- (F)save_json_file
- (F)load_json_file
- (F)backup_json_file
- (F)save_resource_file
- (F)load_resource_file
- (F)backup_resource_file
## Edit
- ~~(Fi)"res://SLib.gd"~~ to (Fi)"res://addons/SLib/SLib.gd"
## Update
## Remove
## Documentation
## Bug Fix
## Other

# [1.0.5](https://github.com/Subject-Team/SLib/releases/tag/1.0.5-S)
## New
- (F)cast_ray_between_points
- (F)get_local_ip
- (M)fast-load
## Edit
## Update
- Some update in plugin
## Remove
## Documentation
## Bug Fix
## Other
- Apply GDScript Style Guide
- Add region manager

# [1.0.4](https://github.com/Subject-Team/SLib/releases/tag/1.0.4-S)
## New
- (F)CustomSort
- (F)GetPath
## Edit
## Update
## Remove
## Documentation
## Bug Fix
## Other

# [1.0.3](https://github.com/Subject-Team/SLib/releases/tag/1.0.3-S)
## New
- (F)FindChildOfClass
- (F)expDecay
- (F)Appear
- (F)Disappear
- (F)PauseChange
- SLibConfig plugin
## Edit
## Update
- (F)SendError
- (F)SendWarning
## Remove
- (P)FullUnique from (F)MergeUnique
## Documentation
## Bug Fix
## Other
- More type hints

# [1.0.2](https://github.com/Subject-Team/SLib/releases/tag/1.0.2-S)
## New
- (F)MergeUnique
## Edit
## Update
## Remove
## Documentation
## Bug Fix
## Other

# [1.0.1](https://github.com/Subject-Team/SLib/releases/tag/1.0.1-S)
## New
## Edit
- ~~(F)OSDefaultOpen~~ to (F)OSOpen
- ~~(P)Variable~~ to (P)Value in (F)SetProjectSetting
## Update
- (F)SendError
- (F)SendWarning
## Remove
## Documentation
### New:
- All
## Bug Fix
- (F)FullPath
## Other
- Add type hints

# [1.0.0](https://github.com/Subject-Team/SLib/releases/tag/1.0.0-S)
## Frist Version

























