## Coding Features & Addons
To code features in the base plugin, you can check the [endless sky github wiki](https://github.com/endless-sky/endless-sky/wiki/CreatingPlugins) to learn how to code things in the [endless sky data format](https://github.com/endless-sky/endless-sky/wiki/DataFormat).

Here are some tips to code addons or create your own plugin:
* Always check the "errors.txt" file in your endless sky directory to find possible coding errors made by you or other contributors.

* Be sure to always code stuff that fits good in the base plugin (*in the same "theme" as the base plugin*).

* Keep your code organized in multiple files.

* Add some more details to your addons, to make it more interesting.

* Check the differents projects in the github repositories to know for what we need help or to find some projects that interest you.

* Use the github wiki if there is something you're not sure about.

## Contributing to the plugin
To contribute to the plugin, you can fork the main branch in the github repository and do your changes to the code then create a pull request that the staff will check.

You can still code the wiki locally and create a pull request from your local repo but we recommend doing this on github, it's easier.

## Using the scripts
In my plugin, I left some bash scripts to help you code faster and test your code faster.

* update.sh:
  * It lets you update your local repo from the main branch of the github repository.

* .devs/run.sh
  * It lets you install you changes in your local repository directly to your endless sky plugins directory to test your code out after.

* .devs/push.sh
  * It lets you push your local changes to a branch named "patch" (*by default but you can chnge it by changin the content of the .branchname file in the .devs directory*) and then merge the branch path to the main branch. It will only work if your account have the permissions to write in the github repository, if you don't, it's useless.