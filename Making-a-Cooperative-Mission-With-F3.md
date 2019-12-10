*IN PROGRESS*

Based on this: https://web.archive.org/web/20171227080541/http://ferstaberinde.com/f3/en//index.php?title=Tutorial:_Cooperative_Mission


## Before you read this tutorial

*Version warning:* The screenshots in this tutorial may have been made with an older version of F3. Don't worry if what's depicted doesn't fully reflect what's on your screen.

This tutorial assumes you already have a basic knowledge of mission editing in ArmA 3. Specifically, you should already know:

* How to open the MP mission editor
* How to place and edit units, triggers, waypoints and markers in the editor
* How to locate and edit mission and script files using a good text editor (like TextPad, NotePad++ or similar)
* How to export your mission for uploading to a dedicated server

If you're not familiar with these tasks you may find the tutorial more challenging, but remember there are people in the BI, Reddit and Folk ARPS communities who are often willing to help new mission makers!

## Introduction
In this illustrated, step-by-step tutorial, you'll create a simple cooperative mission using the F3 mission development framework for ArmA 3.

You'll use many components from F3, but by no means all of them. The tutorial will explain how to configure those components that require input from the mission maker. The tutorial will also explain the components that are automatically enabled simply by using F3 to make the mission.

When you finish this tutorial you'll have a mission that's ready to play on either your locally-hosted server, or uploaded to your community's dedicated server. To help you check that you've correctly followed each step, **a downloadable copy of the tutorial mission folder is linked at the end.**

## The mission you're about to make

In the mission you're about to make, a 14-man squad of NATO infantry will attempt to clear a village of CSAT infantry.

The NATO squad will be employ an ORBAT (order of battle) that means it will be composed of 3 x 4-man fireteams and a 2-man leadership element. Every unit will be playable, allowing the mission to support up to 14 players.

The mission will be no-respawn: it will end successfully if all CSAT units are killed or cleared from the village, or as a failure if all NATO units are killed. The mission will feature a briefing for NATO players and debriefings for both endings.

## Getting started
### Downloading and extracting the F3 build

To begin, visit the [[F3 Releases page|https://github.com/folkarps/F3/releases]] and download the latest version of F3. Save the downloaded .zip archive to a memorable location, such as your downloads folder or desktop. 

Locate your MPMissions folder, which is usually at this location (where YourPlayerName is your own playername):

    \My Documents\Arma 3 Other Profiles\YourPlayerName\MPMissions\

Note: If you don't have an MPMissions folder you can simply create one now.

Copy the downloaded .zip archive to the MPMissions folder and extract it using 7-Zip, WinRAR or a similar application. You should now see 2 items in the MPMissions folder:

    FA3-5-4-release-template.VR (the mission folder)
    FA3-5-4-release-template.VR.zip (the .7z archive you downloaded)
Note: In the FA3-5-4-release-template.VR folder, you'll find a file called ReadMe.md. This is the readme file for F3 itself.

Your MPMissions folder should look something like this:

Tut img 02.png

If it does, congratulations - you're now ready to begin creating your new mission.

## Naming and describing your mission
The name of the mission and name of the mission folder should be the same, or at least very similar. The mission folder is currently named something like FA3-5-4-release-template.VR. The latter part of the folder name, .VR, tells ArmA 3 that that the mission is set on the Virtual Reality map. If the mission folder's name does not end with a valid map name, the ArmA 3 MP editor will not be able to see your mission.

The mission you are about to create will be called Cleared, and will be set on Altis. You could change the mission folder's name to Cleared.Altis, but instead please change it to: fa3_c14_cleared_v1.Altis

Tut img 50.png

This more complex name will convey several bits of information to players and server administrators. Here's what each part of the name means:

|||
|--|--|
|fa3_     | This mission is made with the FA version of F3.      |
|c14_	  | This is an cooperative mission for up to 14 players. |
|cleared_ | This mission is called 'Cleared'.                    |
|v1	  | This is version 1 of the mission.                    |
|.Altis   | This mission takes place on the island of Altis.     |

You'll notice the use of spaces and special characters has been avoided, because these can sometimes create issues.

### Setting up the mission in Arma

Start Arma. Open the mission editor, select Altis as your map, select Open in the top left, and open your mission.

**NOTE:** If you can't find your mission, your mission folder might be in the wrong place.

Before editing the mission yourself, you're going to set up some mission attributes. Start by opening the "General" menu item, under Attributes. Change the mission name to "fa3_c14_cleared_v1", the same as the mission folder name. Put your own name in as the mission author.

In addition to the name, a mission should have a brief description. This helps players and server administrators when picking a mission to play, as it tells them something more about the mission. Your mission is the clearing of a village by infantry, so on the same screen, set the description to "NATO squad clears CSAT infantry from a village".

When you're finished, the screen should look like this:

Tut img 51.png

Congratulations, you've given your mission a name and description. Don't worry if you want to change these later on, you can always re-visit the steps in this section.

## Configuring the mission header
It's good practice to let ArmA 3 know your mission's type and maximum number of players. This is done by editing some code in the description.ext file. In the c14_cleared_v1.Altis folder, locate the description.ext file and open it with your text editor. Near the top of the description.ext file, look for this line:

// F3 - Mission Header
Underneath this line you'll see a block of code that looks like this:

class Header
{
	gameType = Coop;
	minPlayers = 1;
	maxPlayers = 405;
};
Your mission is a cooperative mission, which means it will need a minimum of 1 player; you also know it should have 14 playable units, so the maximum number of players will be 14. Begin by selecting the line:

 	gameType = Coop;
Coop is the way ArmA 3 describes cooperative missions. Since your mission is a cooperative mission, you don't have to edit anything! Now, select the line:

 	minPlayers = 1;
Again, your mission is a cooperative mission which requires a minimum of 1 player, you again don't have to edit anything! Now select the the line:

 	maxPlayers = 405;
Change this line to read:

 	maxPlayers = 14;
When you're finished, that block of code should look like this:

Tut img 52.png

Save the description.ext file, but don't close it yet - you'll need to edit some more lines in this file during the next step.

Configuring the respawn settings
ArmA 3 supports many several different types of respawn, but your mission will not use respawn at all: when the player dies, s/he will be automatically moved into the F3 spectator mode. The code for respawn settings is also located in the description.ext file; look for this line:

// F3 - Respawn Settings
Underneath this line you'll see a block of code that looks like this:

respawn = 1;
respawndelay = 3
The first line in this block defines the type of respawn used by your mission. By default, F3 uses respawn type 1, which actually means no respawn. So you don't have to edit anything!

Save the description.ext file again, but don't close it yet - you'll need to look at some more lines in this file during the next step.

Configuring the loading screen
When your mission is loading, a loading screen displays things like the mission name, the name of the mission's author (you!) and even an image. The code for this is also located in the description.ext file; look for this line:

// F3 - Loading Screen
Underneath this line you'll see a block of code that looks like this:

onLoadName = "*** Insert mission name here. ***";
onLoadMission = "Made with the F3 Mission Development Framework";
author = "*** Insert mission author name here. ***";
loadScreen = "logo.paa";
Your mission is called Cleared, and in this instance it's not necessary for the name to match the mission folder name. So begin by selecting the line:

onLoadName = "*** Insert mission name here. ***";
Change this line to read:

onLoadName = "Cleared";
The next line contains a message about the mission being made with F3, so we'll leave that alone in this tutorial. Continue by selecting the line:

author = "*** Insert mission author name here. ***";
Change this line to read (where YourName is your own player name):

author = "YourName";
The final line in this block defines the special image which is displayed on the loading screen. The image should be in .paa format and located in the mission folder (at the same level as the description.ext file). F3 comes with its own image, so we'll leave that alone in this tutorial. Later, you may want to replace the F3 image file with one of your own. When you're finished, that block of code should look like this:

Tut img 53.png

Later, when you run your mission, you'll see this on your loading screen:

Tut img 54.png

Save the description.ext file again, but don't close it yet - you'll need to look at some more lines in this file during the next step.

Enabling the AI Skill Selector
The AI in ArmA 3 can sometimes be rather too good, and players may complain about the accuracy of their AI foes. The AI Skill Selector component allows the server admin to change the skill-level of AI using parameters for each side (the mission maker enables only the sides s/he wants):

Tut img 82.png

Tut img 83.png

The code for enabling the coop version of this component is found in the description.ext and init.sqf files. To begin, open the description.ext file and look for this line:

// F3 - AI Skill Selector
Underneath this line you'll see a block of code that looks like this:

//	class f_param_AISkill_BLUFOR
//	{
//		title = "$STR_f_param_AISkill_BLUFOR";
//		values[] = {0,1,2,3};
//		texts[] = {$STR_f_param_AISkill_Option0,$STR_f_param_AISkill_Option1,$STR_f_param_AISkill_Option2,$STR_f_param_AISkill_Option3};
//		default = 1;
//		code = "f_param_AISkill_BLUFOR = %1";
//	};
//
//	class f_param_AISkill_OPFOR
//	{
//		title = "$STR_f_param_AISkill_OPFOR";
//		values[] = {0,1,2,3};
//		texts[] = {$STR_f_param_AISkill_Option0,$STR_f_param_AISkill_Option1,$STR_f_param_AISkill_Option2,$STR_f_param_AISkill_Option3};
//		default = 1;
//		code = "f_param_AISkill_OPFOR = %1";
//	};
//
//	class f_param_AISkill_INDP
//	{
//		title = "$STR_f_param_AISkill_INDP";
//		values[] = {0,1,2,3};
//		texts[] = {$STR_f_param_AISkill_Option0,$STR_f_param_AISkill_Option1,$STR_f_param_AISkill_Option2,$STR_f_param_AISkill_Option3};
//		default = 1;
//		code = "f_param_AISkill_INDP = %1";
//	};
For this mission, we are only going to enable AI skill selection for the OPFOR side, which covers the CSAT units. Begin by focusing on these lines:

//	class f_param_AISkill_OPFOR
//	{
//		title = "$STR_f_param_AISkill_OPFOR";
//		values[] = {0,1,2,3};
//		texts[] = {$STR_f_param_AISkill_Option0,$STR_f_param_AISkill_Option1,$STR_f_param_AISkill_Option2,$STR_f_param_AISkill_Option3};
//		default = 1;
//		code = "f_param_AISkill_OPFOR = %1";
//	};
Change this block to read (removing the // at the start of each line):

	class f_param_AISkill_OPFOR
	{
		title = "$STR_f_param_AISkill_OPFOR";
		values[] = {0,1,2,3};
		texts[] = {$STR_f_param_AISkill_Option0,$STR_f_param_AISkill_Option1,$STR_f_param_AISkill_Option2,$STR_f_param_AISkill_Option3};
		default = 1;
		code = "f_param_AISkill_OPFOR = %1";
	};
When you're finished, that block of code should look like this:

Tut img 84.png

Now close the description.ext file. Next, open the init.sqf file and look for this line:

// F3 - AI Skill Selector
Underneath this line you'll see a block of code that looks like this:

// [] execVM "f\setAISKill\f_setAISkill.sqf";
// f_var_civAI = independent; // Optional: The civilian AI will use this side's settings
Removing the // at the start of each line.

When you're finished, that block of code should look like this:

Tut img 85.png

Now close the init.sqf file. Again, don't worry if you want to change any of these configuration options later on, you can always re-visit the steps in this and previous sections.



## Designing the mission
### Selecting your playable units
Start ArmA 3 and open your mission in the MP mission editor. The F3 Folk ARPS Platoons component that is included in F3 means you will see pre-placed platoons for the NATO and FIA (blue icons), CSAT (red icons) and AAF (green icons) sides, plus two CIVILIAN units (purple icons):

Tut img 75.png

Delete all of the pre-placed CIVILIAN (purple icons), CSAT (red icons) and AAF units (green icons) and associated (empty) vehicles. Your mission will not use any of these. Next, delete all pre-placed units and vehicles from the NATO and FIA platoons that are not part of NATO's Alpha squad. Because Alpha squad is made up of three 4-man fireteams and a single 2-man leadership element, the groups to keep are:


GrpNATO_ASL
GrpNATO_A1
GrpNATO_A2
GrpNATO_A3

The quick way to see the name of a group is to mouse-over one its members. This triggers a little tool-tip that displays the first part of the unit's INIT field. In F3, the INIT field of all pre-placed units contains the command that tells ArmA 3 the name of their group:

Tut img 09.png

When you've finished deleting all the pre-placed NATO units and empty vehicles not required for your mission, the NATO platoon should look like this (4 groups, with a total of 14 units):

Tut img 10.png

Positioning the playable units
Ionnina, the village that NATO will attempt to clear in your mission, is located in the North-East of the island of Altis. Just the East is Delfinaki - we'll start the NATO squad there. Here is one possible option for placing the NATO groups:

Tut img 55.png

Positioning the enemy AI units
Place a single CSAT rifle squad in Ionnina. It doesn't matter where you put the squad, as you'll be using a BIS function to get the AIs to patrol the village. Here is one possible option for placing the CSAT rifle squad:

Tut img 56.png

Making the AI units patrol
A quick way of making a group of AI units patrol an area is to use the function BIS_fnc_taskPatrol.

In the editor, select the CSAT rifle squad's leader. Now place a simple MOVE waypoint nearby. In the On Act. part of the waypoint's dialogue, enter this line of code:

[group this, getPos this, 100] call BIS_fnc_taskPatrol;
This will cause the rifle squad to patrol an area within 100m of the waypoint's position. When you are adding the code the dialogue should look like this:

Tut img 67.png

After you have closed the dialogue you should see the waypoint near the CSAT rifle squad, with a line linking it to the squad leader:

Tut img 68.png

Placing some map markers
Map markers can be very useful in briefings. Since your mission is very simple, it only needs a single marker to denote the location of the village. Place an red 'Objective' icon map marker on the camp and name it mkrVillage. Make a note of the map marker's name as you will need that later. When you are creating the new map marker the dialogue should look like this:

Tut img 58.png

Note: F3 comes with 2 pre-placed map markers (named f_insert and f_extract), which can be found near the original location of the pre-placed NATO platoon; delete these pre-placed map markers.

Creating a ending #1 using the Casualties Cap component
Your mission must have two endings: one when all NATO players have been killed (mission failed), and another when all CSAT AI units have been killed or left the nearby area (mission accomplished). To trigger the mission failed ending, your mission will use the Casualties Cap component within F3. The Casualties Cap component automatically senses the percentage of casualties taken by a side (or specific groups), and triggers an ending when that threshold is reached. This is achieved by working closely with the Multiplayer Ending Controller component.

The code that controls the Casualties Cap component is found in the init.sqf file. In the c14_cleared_v1.Altis folder, locate the init.sqf file and open it with your text editor. In the init.sqf file, look for this line:

// F3 - Casualties Cap
Underneath this line you'll see a block of code that includes these lines:

// BLUFOR > NATO
// [BLUFOR,100,1] execVM "f\casualtiesCap\f_CasualtiesCapCheck.sqf";
Your mission will use ending #1 for when 100% of all NATO units are killed. Begin by selecting the line:

// [BLUFOR,100,1] execVM "f\casualtiesCap\f_CasualtiesCapCheck.sqf";
Change this line to read:

[BLUFOR,100,1] execVM "f\casualtiesCap\f_CasualtiesCapCheck.sqf";
When you're finished, that block of code should look like this (screenshot is outdated and refers to an obsolete file-path):

Tut img 59.png

Your mission will now end automatically when all NATO players are killed, then show the appropriate debriefing (detailed instructions for configuring the debriefings are included later in this tutorial).

Creating a ending #2 using a Trigger and the Multiplayer Ending Controller component
To trigger the mission success ending, your mission will use a Trigger placed in the editor and the Multiplayer Ending Controller component. At the centre of Ionnina, place an end trigger and configure it with the following settings:


Parameter	Setting
Shape	Ellipse
Axis A	300
Axis B	300
Timer	Timeout
Min	0
Mid	0
Max	0
Name	(leave bank)
Text	(leave bank)
Type	End #2
Activation	OPFOR
Once
Not present
Condition	this
On Act.	[2] call f_fnc_mpEnd
On Dea.	(leave bank)

When you are creating the trigger the dialogue should look like this:

Tut img 86.png

In the editor's map view, the trigger should look roughly like this:

Tut img 61.png

Your mission will now end automatically when no CSAT AI units are within the trigger area (either because they have been killed or have run away), then show debriefing #2 (detailed instructions for configuring the debriefings are included later in this tutorial). The code in the ON ACT. field of the trigger is from the Multiplayer Ending Controller component