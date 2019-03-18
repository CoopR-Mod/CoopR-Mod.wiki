# Preface
This chapter will describe everything you need to know to start developing and contributing to the CoopR Mod project. To know more about what CoopR is visit [The Idea](https://github.com/CoopR-Mod/CoopR-Mod/wiki/The-Idea). To understand the technical implementation and special cases that come with CoopR-Mod please visit our [Technical Documentation](https://github.com/CoopR-Mod/CoopR-Mod/wiki/Technical-Documentation).

# How to add a new feature
If you are keen to help out the mods development then this guide will tell you how to add a new feature or fix an existing bug. This will help you step by step and by example how to add a new feature to CoopR Mod. Please consider that the example feature is only for tutorial purpose and may not make much sense. You also can now check out a addon template with an example and some notes within the scripts to understand how to use logging macros. Therefore take a look into [New Addon Template](https://github.com/CoopR-Mod/CoopR-Mod/tree/master/contribution/templates/new_addon_template).
## 1. Development Setup
Follow the steps mentioned here: [Setup (Local)](https://github.com/CoopR-Mod/CoopR-Mod/wiki/Setup-(Local))

## 2. Develop The Feature
If the validation of the mod load went fine you can start creating the new feature.

1. Open the mod project you cloned to the `C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr` (or the one you've customized) path.

2. Now let's say we want to create a function that adds +5 [Reputation Points](https://github.com/CoopR-Mod/CoopR-Mod/wiki/Concepts-(CoopR-Mod)#reputation-rpt) to a player. First you should figure out to what scope this feature might belong to. CoopR-Mod has a base structure of addons and tries to create a bit of an architecture here. To see all addons and what their responsibility/scope is take a look at [Addons](https://github.com/CoopR-Mod/CoopR-Mod/wiki/Development-&-Contributing#addons).

3. When reading through the [Addons](https://github.com/CoopR-Mod/CoopR-Mod/wiki/Development-&-Contributing#addons) it sometimes still is not clear where a new feature might belong to. Another way is to search for any existing functions/variables or such that already exists in the code base. Searching for the term **reputation** in the source code shows that there are functions named similar. These functions lie within the **core** addon folder. This indicates that features doing "stuff" with the players reputation belong into the *core* scope and should therefore be added there.

4. At this point it should be known into which addon the new function will be created. The [ArmA Wiki](https://community.bistudio.com/wiki/Arma_3_Functions_Library) tells how to add new functions to a mod. To keep things simple just take a look into the [CfgFunctions.hpp](https://github.com/CoopR-Mod/CoopR-Mod/blob/master/addons/core/CfgFunctions.hpp) of the *core* addon. Look for the namespace of `coopr_core_functions`. Ignore the other namespaces since they are specific to the *core* addon and are out of this guides scope.

5. Now add the new function by adding a new entry. Name the function `boostReputation`. Now you declared a new function for the mod. The ArmA 3 engine will now look for a file called `\core\functions\fn_boostReputation.sqf`.
It should look like this ![](https://i.imgur.com/mrC2zL8.png)

6. You should now create the file in the mentioned path `\core\functions\fn_boostReputation.sqf`. As content simply add this script snippet. This guide is not about SQF or Scripting in ArmA. The code will not be explained.

```
#include "script_component.hpp"
private _currentReputation = player getVariable COOPR_KEY_REPUTATION;
player setVariable [COOPR_KEY_REPUTATION, _currentReputation + 5];
INFO("adding +5 reputation to the player"); // CoopR logging statement
```
7. Run [build_deploy_local.cmd](https://github.com/CoopR-Mod/CoopR-Mod/blob/master/build_deploy_local.cmd) to pack the addon PBOs with the new added function/feature.

8. Now it is time to launch ArmA 3 and test the new function. When starting ArmA 3 now please be sure to have `-filePatching` enabled. More infos [here](https://community.bistudio.com/wiki/Arma_3_Startup_Parameters). You can also enable it via the official Arma 3 Launcher. ![abc](https://i.imgur.com/DyXOmed.png)

9. Just launch a new Virtual Reality (or whatever you like) mission in the editor. Before we can test our function we need to initialize/setup CoopR-Mod. Editor modules are available to do so. Please read the guide on how to setup a simple CoopR mission: [How to setup a mission](https://github.com/CoopR-Mod/CoopR-Mod/wiki/How-to-setup-a-mission).

## 3. Development Guidelines
Please see [Contributing Guidelines](https://github.com/CoopR-Mod/CoopR-Mod/wiki/Contributing-Guidelines) to know how to properly contribute to this project.


