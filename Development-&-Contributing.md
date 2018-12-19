# Preface
This chapter will describe everything you need to know to start developing and therefore contributing to the CoopR Mod project.

## Addons
Listed are all addons separated by different concerns and responsibilities. There are two categories of addons; **system** and **gameplay** that differ between the mods base systematics and the gameplay features being added.
### Core (System)
This addon holds the initial functionality to startup the mod context. Also all project wide .cpp configurations like macro definitions, etc. are placed in here. See the core addon as the bootstrapping for the whole mod. If the setup validation fails in this script logic the whole mod will not be loaded properly.
Core gameplay aspects are also placed here unless they do not own a scope that gives them enough functionality to be extracted into an own addon component.
### Integration (System)
This addon is a bit special. Here are functions that are actually duplicates in naming to the ones defined in the other addons. Why is that? The integration addon holds functions that call functionality from other mods like ACE3 or ALiVE. To integrate those functions into CoopR mod some things need to be done. As a mission create you define the "Integration Module" into your editor. Then you choose what foreign mods you want to integrate. The integration addons logic will then run *last* after all other addons have run. Then it will *override* all functions that will be replaced with the integrated version.

**Example**:
Addon *core* has a function called `coopr_fnc_addPlayerActions`. Without the *integration* addon defined (no module placed in the editor)

