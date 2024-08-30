# Start Contribute
This guide is intended for new contributors. It teaches you the basics of project participation. By contributing, you can improve the project and use better versions of it in your applications. If you are a user reading this page, you can contribute to the bug report by posting a topic.
See here for [Types of contributions](https://github.com/Subject-Team/SLib/wiki/Types-of-contributions)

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