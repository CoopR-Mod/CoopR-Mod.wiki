# Preface
The mission setup is completly done by editor modules. There a quite a lot to get the whole CoopR experience running but this wiki will guide you through each step and tries to describe every part of it.

Please note that every module is always subject to change and might get replaced or removed.

# Minimal Setup
The setup that is needed to have CoopR Mod running at a minimum feature scale. This will not contain any persistence for players. For demo or quick development purposes this setup is the best to use.
* [Core](https://github.com/CoopR-Mod/CoopR-Mod/wiki/How-to-setup-a-mission#coopr-core)
* [HQ](https://github.com/CoopR-Mod/CoopR-Mod/wiki/How-to-setup-a-mission#coopr-hq)
* [Lobby](https://github.com/CoopR-Mod/CoopR-Mod/wiki/How-to-setup-a-mission#coopr-lobby)

# Modules
## CoopR Core
The first and most important module. Without it CoopR will not run at all. It allows to configure the core gameplay features.
### Parameter

| Name| Type| Description |Example|
| ------------- |:-------------|:-------------|:-------------|
| Logging Level|Selection| Defines the logging level for this module and its functions| Official/Local/Custom |
| Reputation per enemy (infantry)|Number| The reputation points gained per hostile infantry elimination|5 |
| Wounded in Action malus multiplier|Number| The negativ modifier for reputation points if players get eliminated before being able to make an after action report | 0.5 |

## CoopR Headquarter
This module defines the location of the Headquarter. Its **position** reflects the spawn position for players joining the configured side and faction.
### Parameter

| Name| Type| Description |Example|
| ------------- |:-------------|:-------------|:-------------|
| Headquarter Boundaries|String| The name of the circle/rectangle marker that defines the boundaries of the headquarters| "myMarkerForHQ" |
| Side |Selection| The side this HQ is setup for.| West/East |
| Faction |String| The faction this HQ is setup for (needs to fit for the side selection) | "BLU_F" |

## CoopR Lobby
The location where new joined players will spawn is defined by the lobby module. It is important to be integrated otherwise players will not have the chance to chose a character and will simply spawn on the editor placed position.
### Parameter

| Name| Type| Description |Example|
| ------------- |:-------------|:-------------|:-------------|
| Logging Level|Selection| Defines the logging level for this module and its functions| Official/Local/Custom |