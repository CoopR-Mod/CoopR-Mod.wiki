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


# Addons
Listed are all addons separated by different concerns and responsibilities. There are two categories of addons; **system** and **gameplay** that differ between the mods base systematics and the gameplay features being added.
### Core (System)
This addon holds the initial functionality to startup the mod context. Also all project wide .cpp configurations like macro definitions, etc. are placed in here. See the core addon as the bootstrapping for the whole mod. If the setup validation fails in this script logic the whole mod will not be loaded properly.
Core gameplay aspects are also placed here unless they do not own a scope that gives them enough functionality to be extracted into an own addon component. At the moment [Character Development](https://github.com/CoopR-Mod/CoopR-Mod/wiki/The-Idea#character-development) and it's squad counterpart is developed in here. As soon as they grow larger in scope they should be extracted into own addons.
### Integration (System)
This addon is a bit special. Here defined functions that are actually duplicates to the ones defined in the other addons. Why is that? The integration addon holds functions that call functionality from other mods like ACE3 or ALiVE. To integrate those functions into CoopR mod some things need to be done. As a mission author you have to define the **Integration Module** into your editor. Then you choose what foreign mods you want to integrate. The integration addons logic will then run *last* after all other addons have run. It is going to *override* functions that should be replaced with the counterpart that holds the integration script logic.

**Example**:
Addon *core* has a function called `coopr_fnc_addPlayerActions`. Without the *integration* addon defined (no *Integration Module* placed in the editor) the functionality of *core* will be called. If the *integration* addon has a function with the **same** name *and* the module is placed in the editor - then the integration module will override (recompile) with it's own function and therefore replacing the function defined by *core*.
### Persistence (Gameplay & System)
Here are all functions defined to persist the player, squad and campaign state to the local database or to the CoopR HQ webservice. Main concern is the conversion of player, squad, etc. state (variables) into a payload to be delivered to the persistence layers. Also calling the CoopR HQ Client extension is done from here.
### Lobby(Gameplay)
Players joining a CoopR mission will be redirect to the lobby where they can manage their characters and select one to play with. The addon consists of functions that are mostly handling user interface events. But besides these functions the lobby addon also defines functions to logout a character from a running mission and all the fetching calls agains the persistence layers which makes it dependent on it.
### Armory (Gameplay)
A collection of functions that handles the armory user interface interaction and how the mission makers can create the contents of the armory. The scripts also handle any determination of player roles regarding in what equipment they are allowed to received depending on their perk, skillset, etc.
### Intelligence (Gameplay)
All functionality that enables players to gather intelligence information (see [Intelligence & Informations](https://github.com/CoopR-Mod/CoopR-Mod/wiki/Concepts-(CoopR-Mod)#intelligence--informations) for details) and deliver them to the intelligence officer NPC. These functions will handle everything from simply dropping intel items on elimination of units to marking the enemy positions on the map when enough intel information is collected.
### Supply (Gameplay)
Defines all scripts for the supplement features described in [Resources & Supplements](https://github.com/CoopR-Mod/CoopR-Mod/wiki/Concepts-(CoopR-Mod)#resources--supplement) and as rough [idea description](https://github.com/CoopR-Mod/CoopR-Mod/wiki/The-Idea#resources--supplement). This includes dialogs for the supply request menu and logic to determine if a squad/player is able to call for supplies etc. Also the logic for onfield nourishments like water and food is defined in here.
# Contributing Guidelines

When contributing to this repository, please first discuss the change you wish to make via issue,
email, or any other method with the owners of this repository before making a change. 

Please note we have a code of conduct, please follow it in all your interactions with the project.

## Pull Request Process

### Git Workflow
* Checkout the ``development`` branch
* Pull the actual state of the ``development`` branch
* Create a feature branch by this convention: ``feature/<short_description>``
* *Do stuff*
* Commit messages **need** to be written as [conventional commits](https://www.conventionalcommits.org/en/v1.0.0-beta.2/#specification)
(example: `feat(reputation): add logic to determine current reputation`)
* Push your feature branch
* Create a pull request -> `development`
* Await review and communicate

### Code of Conduct
[Code of Conduct here](https://github.com/CoopR-Mod/CoopR-Mod/blob/master/CONTRIBUTING.md#code-of-conduct)

# References
## build_deploy_local.cmd output
```
C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>build_deploy_local.cmd

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>call build

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>SET armake64="tools\armake_w64.exe"

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>SET validator="tools\sqf_validator.py"

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>SET dest="@CoopR\addons"

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>python "tools\sqf_validator.py"
Validating SQF
------
Checked 89 files
Errors detected: 0
SQF validation PASSED

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>rmdir /Q /S "@CoopR"

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>mkdir "@CoopR\addons"

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>"tools\armake_w64.exe" build -p addons\persistence "@CoopR\addons"\character.pbo

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>"tools\armake_w64.exe" build -p addons\core "@CoopR\addons"\core.pbo

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>"tools\armake_w64.exe" build -p addons\armory "@CoopR\addons"\armory.pbo

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>"tools\armake_w64.exe" build -p addons\integration "@CoopR\addons"\integration.pbo

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>"tools\armake_w64.exe" build -p addons\intelligence "@CoopR\addons"\intelligence.pbo

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>"tools\armake_w64.exe" build -p addons\lobby "@CoopR\addons"\lobby.pbo

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>"tools\armake_w64.exe" build -p addons\supply "@CoopR\addons"\supply.pbo

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>copy mod.cpp @CoopR\mod.cpp
        1 Datei(en) kopiert.

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>mkdir @CoopR\keys

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>xcopy /S keys @CoopR\keys
keys\CoopR.bikey
1 Datei(en) kopiert

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>call deploy_local

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>SET modpath="C:\Program Files (x86)\Steam\steamapps\common\Arma 3\!Workshop\@CoopR\"

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>SET dest="C:\Program Files (x86)\Steam\steamapps\common\Arma 3\!Workshop\"

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>rmdir /Q /S "C:\Program Files (x86)\Steam\steamapps\common\Arma 3\!Workshop\@CoopR\"

C:\Program Files (x86)\Steam\steamapps\common\Arma 3\x\coopr>xcopy /E /H "@CoopR" "C:\Program Files (x86)\Steam\steamapps\common\Arma 3\!Workshop\@CoopR\"
@CoopR\mod.cpp
@CoopR\addons\armory.pbo
@CoopR\addons\character.pbo
@CoopR\addons\core.pbo
@CoopR\addons\integration.pbo
@CoopR\addons\intelligence.pbo
@CoopR\addons\lobby.pbo
@CoopR\addons\supply.pbo
@CoopR\keys\CoopR.bikey
9 Datei(en) kopiert
```