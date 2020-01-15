# Preface
When a squad is on a mission they are allowed to leave the HQ with their resources and assigned vehicles. The squad has to maintain all those items throughout the mission. Since a mission can last several hours or days it is important for the squad to bring food and equipment for temporary sheltering/camping. Missions are being generated out of recon reports. One example would be the observation of a small enemy outpost. After the recon mission finished successfully and the outpost has been discovered there will most likely be a new mission avaiable to attack this outpost.
# Combat Missions
## Sniper Team Mission
This is a mission type for solo players or small duos. Surely whole squads can take part in such a mission but be sure there won't be much of a challenge for them. The team is assigned to high value targets or very small populated enemy positions.

## JTAC / Artillery Observer Mission
This mission is mostly assigned against static armor or mechanized enemy units. Sometimes platoon sized enemy units that are defending fortified positions might be valid targets for this mission type as well.

## Assault Missions
These missions will define rather small operations for single squads. Objective is very often the assault of small outposts where the enemy is mostly static and low risk of failure is guaranteed. To complete these kind of missions the enemy units have to be eliminated in the given area and sometimes the squad has to garrison the outpost until further orders are defined.

## Asymmetric Missions
The objective is to disrupt the enemy and scatter their organisation. This includes hit and run missions, mining of roads and placing other explosive devices and sabotage of vehicles. These missions sometimes can last several days. This for instance is because hit and run actions need several tactical retreats. The Squad therefore has to make sure they have equipment to build conceiled encampments.

## Conquer Missions
These missions include a coordinate attack of several squads. Therefore a whole platoon needs to be assigned. The headquarter will only approve this missions if enough squads are stated ready to take part in this operation. Scheduling is done via the CoopR-HQ webapp.

# Recon Missions
A squad will be assigned to a recon mission to discover and describe enemy locations and movement. This undergoing needs to be planned very well. Squads need to infiltrate enemy territory without any support and will be on their own. A recon mission can take up several hours. Squads will be dropped outside enemy territory and then have to march their way up to the recon target. When the recon target is reached the squad needs to provide as much information about enemy activity as possible. A squad will have to write down observations (RECONREP or SPOTREP) and then broadcast it to the headquarter. Broadcasting recon results is done by using a radio communication device. If no radio communication device is in use the recon squad has to report the results when returning to the headquarter. This might take up a lot of time since evaluation of the recon results can only start when the results are delivered. The headquarter will then evaluate the recon results. Depending on quality (accuracy) of the results the headquarter will create attack missions out of it. If the accuracy of a recon result is not sufficient enough there will be no attack missions. This will slow down campaign progression since there is no combat happening.

## Recon Reports
When observing enemy activity a squad has to take notes of the most important informations like enemy unit kind, strength, position and behaviour. To actually bring these notes into the game mechanics a dialog can be opened to write down notes. When using CoopR-Mod with ALiVE you can also use the SPOTREP feature. A created recon report has to be brought to the headquarter so they can evaluate it and create attack orders out of these informations. To deliver a recon report you can use a radio communication device to directly broadcast the results or report them by "hand" by approaching the intelligence NPC in the headquarters.

## Recon Report Accuracy
So there is a squad that completed a recon mission. They were in a hurry and therefore did not really put much detail into their report. How can this behaviour be punished somehow? In a real military situation nobody would act like this. Yet ArmA 3 is a game and people tend to be lazy. The accuracy of a recon report will be checked by the validation of reports game logic. This will ensure that players will not arbitrary put markers on the map. If a report is not accurate enough to the "real" situation (which is checked by the game logic) then there will no mission be created for that report. On the other hand the reporting squad will receive a reputation penalty since their reports have no real value and their actions are a waste of resources.

### Validation of reports
Before a recon report will be converted into a real mission mission there needs to be a validation. The validation will check if the reports are accurate enough to have a mission created out of it. This will work in a step by step check of what has been reported and what really is. The accuracy will start at 100% percent and then will downgraded for every divergence.

**These are the steps of validation:**

| Step| Description  |
| ------------- |:-------------|
|checkBehaviour| The first check is about the observed behaviour of a given unit. This is the most important information for the next steps of validation to come. If a reported unit is defined as "Static" then the validation area of the recon report is rather small. This is because an enemy unit that is defined as "Static" should not move. If it is defined as "Patroling" then the area of validation will be way larger but not larger then the maximum allowed report range |
| hasEnemies | Checks if the recon report area contains any enemy units in the allowed range. This range is determined by the *checkBehaviour* step beforehand. If there are no enemy units in the area the report will be weighted as 0% in accuracy since nothing is actually there. One example would be a player observing a street and spotting and reporting an enemy vehicle down the road. If the player defines the reported vehicle as "Static" then the report is 0% accurate. If the reports is defined as for instance "Moving" then it will be 100% accurate since the reported vehicle _was_ at the given position but now isn't anymore because it is _moving_. In this case there won't be an attack mission generated because there is nothing to attack|
|checkStrength | In this phase the strength of the reported enemy will be validated. Note that if the reported strength is *higher* then the actual enemy strength the player will receive a very slight accuracy penalty. It is therefore always better to assume *more* enemy units than too few. Always count on the worst! |
|checkType | This step will check for the type of an enemy unit. It is very difficult to differ between different armaments of units. This check will not be too picky. If a motorized unit is report it doesn't matter if they have an HMG or Anti-Tank mounted. A player will receive a bonus accuracy if the report fits exactly but he will not receive a penalty for not reporting it exactly |

## Mission Generation
Recon reports are the resource CoopR needs to create mission missions. Different reports will result in different kind of missions. It is important to note that only reports that have an accuracy **above 60%** are used for mission generation. All below this threshold will be used for Re-Recon missions. Here are some examples how different report data results in different mission types:

| Recon Report| Mission Type|
| ------------- |-------------:|
|Fireteam, Infantry, Static| Sniper Team |
|Fireteam, Motorized, Static| Sniper Team |
|Squad, Infantry, Static| Assault |
|Squad, Infantry, Patroling| Asymmetric|
|Squad, Motorized, Patroling| Asymmetric|
|Squad, Infantry, Defending| Conquer|
|Platoon, Infantry, Defending| Conquer|
|Platoon, Infantry, Static| Artillery Observer|
|Platoon, Infantry, Patroling/Moving| Planned Ambush|

### Freshness of reports
When a recon report is delivered it automatically generates a mission and puts it into the mission queue. Now it can happen that for instance no squad will pop this queue and therefore the first mission to get from the queue is still a very old one. There is a freshness check to validate the queue now and then. This will guarantee that missions generated out of recon reports will still be visited by enemy units. The freshness check can either check the timestamp of the created mission or the mission area itself if any enemy units are still in the area. Or both!

## Re-Recon Missions
In case the recon report is not accurate enough (below 60% accuracy) it will be put into the Re-Recon queue. This means a squad is missioned to return to the former recon position and rechecks the report. After that the rechecked report is broadcasted to the headquarter again. This time the validation phase will be a bit different. First the normal accuracy validation will happen. Afterwards the first and the new report will be compared. If the second report matches in more than 70% with the old one it is handled like the validation went wrong and the former report was actually right. This is still kinda dependend on the validation accuracy value. If the validation says 50% then it will be positively validated. If the validation was very low like for instance 20% then even when the new report matches 100% it won't be counted as accurate. This is to prevent players forcefully trying to generate a mission at a location where no enemy is.


# Mission Planning
## Resources & Supplements
The squadleader/groupleader has the option to request supplies for future missions through a communication device. When requesting the PRIO of a squad is evaluated and therefore requests are approved or denied. A supply transport will spawn after a configurable delivery time and move to the specific dropoff position. The squads job is to unload the vehicle and store the resources in their squad stashes.

**Planned resources:**

| Type| Description  |
| ------------- |:-------------|
| Ammunition| Ammo resources for different weapon types (the squad has access to)|
| Equipment| Everything from mines to other special equipments important for a mission (like the [ACE3 Stuff](https://ace3mod.com/wiki/class-names.html))|
| Nourishment| If your mission takes longer than a day it is crucial to have the right amount of food and water with you |

# Infiltration & Exfiltration
A squad is not owning a vehicle pool. They have to request vehicles for their missions. Most importantly for missions is that they "book" infiltration and exfiltration vehicles. If a squad is out for an attack mission they need to be brought there by air for instance. But before they are deployed into the mission they also have to define when and where the transport helicopter has to return to pick them up again. If the squad will not appear at the exfiltration point as defined in the scheduling - the helicopter will leave the scene without them. Leaving them on their own. Surely the squad can request a new transport helicopter but this is out of the the planned situation and will result in a reputation and priority point penalty for the whole squad.

# Filler Missions
To have a little contrast to normal combat missions there will be some little missions which might be a bit stupid but funny somehow. They surely are good to grind a bit of reputation while there is no new mission existing OR the squad leader is busy planning the assigned squad mission.

Here is a little brainstorming for Filler Missions:

| Type| Description  |
| ------------- |:-------------|
| Generals Chauffeur | The general is visiting the headquarters. He is landing at the helipad. Grab a jeep and do what is most important for the mission. Pick him up!|
| Helping Hands | A supply truck with important equipment arrived at the headquarters. Help out the unloading as quickly as you can!|
| Comradeship | Your comrades at the outpost need supplies and the designated logistics soldier is ill. You have to step in for him!|
| Maintenance| Keep your equipment clean and in order. You will be issued several missions to provide an enjoyable enviroment for everybody ;)|
