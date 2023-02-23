# Menu:
* [Request feature & Report bugs](https://github.com/OcelotWalrus/Cromha-Expansion-plugin/wiki/Contributor-Guide#request-feature--report-bugs)
  * [Reporting bugs](https://github.com/OcelotWalrus/Cromha-Expansion-plugin/wiki/Contributor-Guide#reporting-bugs)
  * [Requesting Features](https://github.com/OcelotWalrus/Cromha-Expansion-plugin/wiki/Contributor-Guide#requesting-features)
* [Adding your own code](https://github.com/OcelotWalrus/Cromha-Expansion-plugin/wiki/Contributor-Guide#adding-your-own-code)
  * [Coding Features & Add-ons](https://github.com/OcelotWalrus/Cromha-Expansion-plugin/wiki/Contributor-Guide#coding-features--add-ons)
  * [Apply your code to the base plugin](https://github.com/OcelotWalrus/Cromha-Expansion-plugin/wiki/Contributor-Guide#apply-your-code-to-the-base-plugin)
  * [Using the scripts](https://github.com/OcelotWalrus/Cromha-Expansion-plugin/wiki/Contributor-Guide#using-the-scripts)

# Request feature & Report bugs
## Reporting bugs
You can report bugs by opening an issue [here](https://github.com/OcelotWalrus/Cromha-Expansion-plugin/issues). Then select the "bug report" option. It will automatically create a pattern to help you making the report clearer. We will answer you the fastest possible and solve the bug.

It will look like something like this:

    **Describe the bug**
    A clear and concise description of what the bug is.

    **To Reproduce**
    Steps to reproduce the behavior:
    1. Go to '...'
    2. Click on '....'
    3. Scroll down to '....'
    4. See error

    **Expected behavior**
    A clear and concise description of what you expected to happen.

    **Screenshots**
    If applicable, add screenshots to help explain your problem.

    **Additional context**
    Add any other context about the problem here.

## Requesting Features
You can also request features threw the issues menu on the github repository that you can find [here](https://github.com/OcelotWalrus/Cromha-Expansion-plugin/issues). Open an issue and select the "Feature Request" option. It will automatically create a pattern to help you improve your request and make it clearer to us.

It will look like something like this:

    **Is your feature request related to a problem? Please describe.**
    A clear and concise description of what the problem is. Ex. I'm always frustrated when [...]

    **Describe the solution you'd like**
    A clear and concise description of what you want to happen.

    **Describe alternatives you've considered**
    A clear and concise description of any alternative solutions or features you've considered.

    **Additional context**
    Add any other context or screenshots about the feature request here.


# Adding your own code
## Coding Features & Add-ons
To code features in the base plugin, you can check the [endless sky github wiki](https://github.com/endless-sky/endless-sky/wiki/CreatingPlugins) to learn how to code things in the [endless sky data format](https://github.com/endless-sky/endless-sky/wiki/DataFormat).

Note that you can create your own codespace and work on it if you prefer.

Here are some tips to code addons or create your own plugin:
* Always check the "errors.txt" file in your endless sky directory to find possible coding errors made by you or other contributors.

* Be sure to always code stuff that fits good in the base plugin (*in the same "theme" as the base plugin*).

* Keep your code organized in multiple files.

* Add some more details to your addons, to make it more interesting.

* Check the differents projects in the github repositories to know for what we need help or to find some projects that interest you.

* Use the github wiki if there is something you're not sure about.

## Apply your code to the base plugin
To contribute to the plugin, you can fork the main branch in the github repository and do your changes to the code then create a pull request that the staff will check.

You can still code the wiki locally and create a pull request from your local repo but we recommend doing this on github, it's easier.

## Using the scripts
In my plugin, I left some bash scripts to help you code faster and test your code faster.

* update.sh or update.bat:
  * It lets you update your local repo from the main branch of the github repository.

* .devs/run.py
  * It lets you install you changes in your local repository directly to your endless sky plugins directory to test your code out after.

* .devs/push.sh
  * It lets you push your local changes to a branch that you can choose. It will only work if your account have the permissions to write in the github repository, if you don't, it's useless.

* .devs/update.py
  * Instead of updating the local repo and pushing the updates to the endless sky plugin directory, this will just update the local repo.