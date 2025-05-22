# Start Contribute
This guide is intended for new contributors. It teaches you the basics of project participation. By contributing, you can improve the project and use better versions of it in your applications. If you are a user reading this page, you can contribute to the bug report by posting a topic.
See [here](https://github.com/Subject-Team/SLib/wiki/Types-of-contributions) for Types of contributions.

## Wiki

In SLib, wikis are places used to maintain online documents, you can contribute to the project by developing them, but be sure to create an issue with a wiki tag before making changes.

## Godot Documentation

One of the ways to develop the project is to expand its offline documentation that can be used internally in Godot, you can modify them by creating Pull Requests or sending issues with the documentation tag.

## File Cleanup

One of the problems of the SLib project is the problems in Git, if you can optimize them, you can send an issue or pull request with the Git tag.

## Welcome to new users

New members need guidance, if you have enough experience with SLib you can help them, the best way is to look for issues taged "I am new". You can invite new users to SLib to join our community. You can also modify the direction of new users.

## License

If you come across an undefined issue with licenses, you can report it with an issue with the license tag.

## Security Support

Simple security tests are automatically performed on SLib, but you can perform additional tests and submit them with the security tag.

## C# Support

SLib is currently only available for GDScript, but to improve the code quality of all Godot users, which is the ultimate goal of SLib, we also need a C# version of it. If you are able to understand C# and GDScript at the same time, you can develop Help us with its C# version.

## Submit Issues

Issues are one of the best ways to get involved:
* bug
* contribute
* documentation
* duplicate
* education
* enhancement
* general
* git
* good first issue
* help wanted
* I am new
* installation
* invalid
* license
* question
* security
* wiki
* wontfix

## Discussions

Discussions are a place for interaction in the SLib community, you can contribute to the development of the project by participating in the discussions.

## Teach

If you have enough experience and knowledge in SLib, you can help the project by teaching newbies.

## Translations

If you have translation skills, you can translate the documentation to help globalize SLib.

## Animations

You can add new animations or improve current animations for SLib Animation System.

## Parallel development
### Basic setup
These steps will help you setup with Godot and Github to start contributing your changes to this repository
1. Download [Godot](https://godotengine.org/download/) from their website or from [steam](https://store.steampowered.com/app/404790/Godot_Engine/).
2. Create a [Github account](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github) if you do not already have one
3. Install [git](https://docs.github.com/en/get-started/getting-started-with-git/set-up-git) for a command line interface or [Github desktop](https://docs.github.com/en/desktop/overview/getting-started-with-github-desktop) for a graphical interface (recommended).
4. Fork this repositoy. See [this guide](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo?tool=webui) if you use git or [this guide](https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-and-forking-repositories-from-github-desktop) if you use Github desktop (recommended)
5. Clone your fork to your local computer if you haven't already. You can now launch Godot and [open the project](https://docs.godotengine.org/en/stable/tutorials/editor/project_manager.html#opening-and-importing-projects). If you're new to Godot, read their [getting started](https://docs.godotengine.org/en/stable/getting_started/step_by_step/index.html) guide.

### Make your changes
These steps show you how to make a simple change to the library
1. Before you can start making changes, make a branch using [git](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository) or [Github Desktop](https://docs.github.com/en/desktop/overview/getting-started-with-github-desktop#making-changes-in-a-branch) (recommended)
2. Open the project in Godot if you haven't already
3. Open ```Slib.gd``` file.
4. Create, edit or erase codes.
5. For test, use _ready function and create it in top of functions, write your function name and parameters and use F5.
6. If you need better test, install your library in a new godot project and use it. [How To Install?](https://github.com/Subject-Team/SLib?tab=readme-ov-file#how-to-install)
7. Write documentation in top of edited code, see [here](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_documentation_comments.html) for description.
8. Remove _ready function and save file.
9. To commit your changes to your branch, read [this guide](https://docs.github.com/en/desktop/overview/getting-started-with-github-desktop#making-changes-in-a-branch) for Github Desktop (recommended) or [this guide](https://docs.github.com/en/get-started/using-git/pushing-commits-to-a-remote-repository) for git
10. Lastly, [create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request#creating-the-pull-request).