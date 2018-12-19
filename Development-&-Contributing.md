# Preface
This chapter will describe everything you need to know to start developing and therefore contributing to the CoopR Mod project.

## Addons
Listed are all addons separated by different concerns and responsibilities. There are two categories of addons: **System** and **Gameplay** that differ between the mods base systematics and the gameplay features being added.
### Core (System)
This addon holds the initial functionality to startup the mod context. Also all project wide .cpp configurations like macro definitions, etc. are placed in here. See the core addon as the bootstrapping for the whole mod. If the setup validation fails in this script logic the whole mod will not be loaded properly.
Core gameplay aspects are also placed here unless they do not own a scope that gives them enough functionality to be extracted into an own addon component.
### Integration (System)
