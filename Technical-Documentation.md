# Preface
The following text will cover all CoopR-Mod specific technical details.
# Macros
This mod defines some macros to help development and have one location for change for globally used values. These macros are therefore used as named placeholders for complex static values like predefined arrays or as some kind of static configuration for hardcoded values. The definition of all global macros is within the [Core](https://github.com/CoopR-Mod/CoopR-Mod/wiki/Development-&-Contributing#core-system) addon. This is also the reason why all other addons have to be dependend on the core addon. As stated in every addons **config.cpp**:
```
 requiredAddons[] = {
            "coopr_core"
        };
```
Macros are separated into contexts and therefore in differently named .cpp files. Here is a list of all actually used macro definitions.
## Global Macros
| Name| Responsibility|
| ------------- |:-------------|
|debug.hpp|defines all macros for the use of debugging/log messages|
|constants.hpp|defines constants to make flags or boolean parameters easier to read (might get merged with globals.hpp)|
|define.hpp|conventional file for predefined classes for GUI development|
|globals.hpp|defines globally used hash keys and complex values as named macros|
|helper.hpp|defines macros to avoid boilerplate SQF keywords or functions|
|testing.hpp|defines macros for unit tests|
## Addon Macros
Each addon has to define some concrete values like the context name of the addon (needed for debugging/log messages) and such. These are defined via the **script_component.hpp** file that is located in every addon folder. All addon function specific macros are defined here as well.

# Debugging
CoopR-Mod defines several macros for logging. You can find the definition in [debug.hpp](https://github.com/CoopR-Mod/CoopR-Mod/blob/master/addons/core/debug.hpp). This is the logging format:
```
[<machine>] COOPR.<addon>.<level> - "the log text"
```
So if you use a INFO log macro `INFO("this works")` in a function that is defined in the **lobby** addon and the function is only executed on the server the output would look like this:
```
[Server] COOPR.LOBBY.info - "this works"
```
## Common Logging
| Name| Example |
| ------------- |:-------------|
|INFO|INFO("This is an information")|
|INFO2|INFO2("This is an information about %1", "stuff I saw")|
|INFO3|INFO3("This is an information about %1 and %2", "stuff I saw", "not saw")|
|DEBUG|DEBUG("This is a debug")|
|DEBUG2|DEBUG2("This is a debug about %1", "stuff I saw")|
|DEBUG3|DEBUG3("This is a debugabout %1 and %2", "stuff I saw", "not saw")|
|ERROR|ERROR("This is an error")|

## Special Logging
This log statement should only be used when no logging setup was executed since it does not depend on defined log levels. This is actually only the case before modules have been setup and therefore it is called "SETUPERROR".

| Name| Example |
| ------------- |:-------------|
|SETUPERROR|SETUPERROR("This module failed to setup")|

## Implementation
The debugging functionality is implemented by having a function [setLogLevel](https://github.com/CoopR-Mod/CoopR-Mod/blob/master/addons/core/helper/fn_setLogLevel.sqf) and [getLogLevel](https://github.com/CoopR-Mod/CoopR-Mod/blob/master/addons/core/helper/fn_setLogLevel.sqf). The internal data struture is a CBA hash to store the log level of each addon context. The setter is used in every module setup function like for instance [setupCoreModule](https://github.com/CoopR-Mod/CoopR-Mod/blob/master/addons/core/init/fn_setupCoreModule.sqf). The getter is called by the mentioned debugging macros like DEBUG or INFO to determine if a log statement should be printed or not. If the log level is set to "Info" only INFO debug macros will be used. If it is set to "Debug" all debug macros will be used.
