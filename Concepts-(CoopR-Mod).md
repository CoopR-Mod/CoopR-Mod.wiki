# Preface
The following concepts were roughly defined at the beginning of the development of CoopR Mod but evolved into full concepts towards the release of v1.0. Everything listed here is _subject to change_ and _work in progress_
# Common Gameplay
## Desertion Zone
If not assigned to a task/mission players are **not** allowed to leave their HQ base. They need to stay within the boundaries. Leaving these will trigger a countdown. If the countdown is expired the players will be spawned back to the HQ and receive a desertion marker/debuff.
## Missions/Tasks
When a squad is on a mission they are allowed to leave the HQ with their resources and assigned vehicles. The squad has to maintain all those items throughout the mission. Since a mission can last several hours or days it is important for the squad to bring food and equipment for temporary sheltering/camping.
### Mission Types
#### Recon
These missions will be launched if no attack tasks are available. A squad is therefore tasked to recon a specific area and mark enemy movement. When reporting enemy locations the HQ will generate attack missions out of these. A recon mission can maybe last longer than a day since the squad has to infiltrate enemy territory and observe the area for a given time and afterwards exfiltrate the area safely. When enemy movement is spotted - the squad can report via a RECONREP. The RECONREP does not have to be 100% accurate. For instance if the squad is spotting a group of three hostile soldiers but are unsure if there are more maybe more than three they can tell the enemy has strength in platoon size. It is always better to assume worse situations. If the report is completely out aside from reality the squad might receive a negative recon reputation. So be sure to mark what you really see and not only what you assume.

##### ALiVE Integration
This task can be integrated with ALiVE. Therefore RECONREPs will be substituted by SPOTREPs. Possible recon objectives will be determined by ALiVE OPCOM objectives (low priority ones). When a SPOTREP is created the reports need to be broadcasted to the HQ. When done CoopR will create ALiVE tasks for those recon results.

#### Attack
Small attack/cripple tasks where a squad is ordered to assault enemy patrols or weak fortifications. These missions are normally a result out of recon missions where other squads find enemy locations. The HQ will then constructs attack missions out of these.
## SITREP
For the cause of information distribution it is also very important to provide the whole side's player base with SITREPs about a squads situation. When on a mission the squadleader needs to publish SITREPs about state of ammunition and other equipment. These informations are visible to all other squads/players. This way one squad can help out another squad with supply deliveries etc.
# Character
When joining a CoopR mission the first thing you'll see is the character selection menu. Here you can choose a role and a name for your specific character. Every player (by SteamID) can have up to three different characters. Characters can be removed at any time.
## Reputation (RPT)
Characters can receive reputation points for eliminating enemy units, vehicles, etc. Completing missions will give a fair amount of reputation points as well. In the future different actions, for instance giving an allied unit medical aid and such will add to the reputation system of the character as well.
Important to note is that a character will only receive the full amount of reputation points when he completes a mission. Completing missions is defined by reporting After Action Reports (AAR) to the Commander NPC unit. When a character is not able to survive throughout a mission he will still receive 1/5 of the total amount of temporary reputation.
### Temporary Reputation (TRPT)
Whilst on a mission a character will achieve temporary reputation points. These will stay as long as the character is alive. When the character is Wounded in Action (WIA) he will lose his TRPT amount where 1/5 will be converted into RPT. Completing a mission through an AAR will convert the full amount of TRPT into RPT.
## Wounded in Action (WIA)
When a character is eliminated throughout a mission he will turn into the state of a wounded in action combatant. The player will be redirected to the character selection screen where he can see the cooldown timer for when the character will be ready to be played again. Meanwhile the player can use one of the other two characters if they aren't also in the WIA state.

# Squad
## Priority Rating (PRIO)
A squad needs resources like ammunition, weaponsystems and vehicles. These can be requested by the High Commands supply service. The amount of PRIO determines what kind of weapons you are allowed to received and the time it takes to deliver. A squad that fails 3/4 of their missions or constantly loses their vehicles in combat will have a low PRIO rating and therefore has no chance to receive high tech equipment like drones or APCs.

# Resources & Supplement
The squadleader/groupleader has the option to request supplies for future missions through a communication device. When requesting the PRIO of a squad is evaluated and therefore requests are approved or denied. A supply transport will spawn after a configurable delivery time and move to the specific dropoff position. The squads job is to unload the vehicle and store the resources in their squad stashes.

**Planned resources:**

| Type| Description  |
| ------------- |:-------------|
| Ammunition| Ammo resources for different weapon types (the squad has access to)|
| Equipment| Everything from mines to other special equipments important for a mission (like the [ACE3 Stuff](https://ace3mod.com/wiki/class-names.html))|
| Nourishment| If your mission takes longer than a day it is crucial to have the right amount of food and water with you |

# Squad vs. Squad
Squads can be confronted with other enemy player squads. These events might not occure very often in the normal mission based gameplay since the battlefield is huge and the other enemy players might be deployed on the other end of the map. But still there is a huge thrill in every contact because it might happen there are enemy players among the hostiles.
## Insurgents vs. Conventional Forces
The players can choose between joining the _Insurgents_ or the _Conventional Forces_ side. Both differ completly in gameplay mechanics. The following will describe each unique experiences.
## Conventional Forces
When joining the Conventional Forces side you will spawn into the forward operation base after creating a new character. Here you have access to the armory and your squads resources. The Commander NPC will give away missions/tasks and the Intelligence NPC is providing informations about enemy (player and AI) movement and positions. Also there is a supplement area where supply transport vehicles will arrive at and the players have to unload the delivered resources. This whole base setup is fixed. There base can not be moved to another location. This makes it vulnerable to enemy special ops. A CoopR mission maker should therefore have a balanced setup to have enough patrols and garrison to keep the base safe. 
## Insurgents
The main different for the insurgents side is that they do not have a fixed base. They need to define a building as "ammo and weapon stash". That makes this building a persistent deposit for weapons and equipment. The flexibility in defining a stash comes with the withdraw of being extremly vulnerable. If discovered - the stash can be easily destroyed by the _Conventional Forces_. Insurgents players blend very well into the civilian population and if not behaving suspiciously AI players or AI will not discover you.
## Intelligence & Informations
The main part of Squad vs. Squad gameplay is to figure out where the enemy player units are. Disabling player structures or characters is the best way to throttle down their campaign progress. Therefore some mechanics are being implemented to enforce this type of gameplay
## Documents (Conventional Forces only)
The Conventional Forces side will have a chance to find/loot documents when fighting AI or player enemy units. These documents can then be given to the Intelligence Officer NPC and analyzed. When enough documents are brought to the Intelligence Officer NPC enemy positions will be revealed. For instance the position of the insurgents ammo stash might be located roughly. To narrow down the location on the ammo stash you have to deliver even more intelligence informations. Meanwhile the insurgents always have the chance to move their ammo stash which will result in a reset of the location indicator. In summary the insurgents have to constantly move their positions to avoid being discovered. The conventionals therefore have to "farm" intelligence items as fast as they can to finally discover the ammo stash and land a big hit on resources of the insurgents side.
## Recon Results
Players can take part in recon missions where they observe enemy movements for a certain amount of time. This will also add to the overall intelligence outcome for the specific side. Players some times have to observe target for several hours or time intervals to have the best information gain. Special recon equipment will help to speed up information gathering. Recon operations are a save way to add intelligence information for a side. Also lonewolf players will find their core gameplay with this. For instance a sniper squad can head out to eliminate a HVT and combine it with recon enemy bevahiour at the same time.
# Vehicle Pool
_wip_