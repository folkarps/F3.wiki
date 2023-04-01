How to update a FA3.5.6 mission to FA3.5.7. Note this guide assumes you used the release version of FA3.5.6, not any intermediate version e.g. added in-dev radio system. If you did use an intermediate version this guide can still be used but don't follow it blindly!

For this guide you'll need to download the release zip from [the release page](https://github.com/folkarps/F3/releases/tag/v3.5.7) (the "release-template" file)

# `f` files

## assignGear
This is only applicable if you've made no customisations to assignGear. If you have, you probably want to let it be.
1. Delete `f/assignGear`
2. Copy in `f/assignGear` from the release zip

## briefing
1. Copy/replace `f/briefing/fn_createBriefing.sqf` from the release zip

## CasCap
1. Copy/replace `f/casualtiesCap/f_CasualtiesCapCheck.sqf` from the release zip

## disableThermals
1. Copy/replace `f/disableThermals/fn_disableThermals.sqf` from the release zip

## functions.hpp
1. Copy/replace `f/functions.hpp` from the release zip

## groupMarkers
1. Copy/replace `f/groupMarkers/f_setLocalGroupMarkers.sqf` from the release zip

## missionConditions
1. Delete `f/missionConditions`
2. Copy `f/missionConditions` from the release zip

## Spectator
1. Delete `f/spect`
2. Copy `f/spect` from the release zip

## New Components
1. Copy `f/brakeOverride` from the release zip
2. Copy `f/fcs` from the release zip
3. Copy `f/radio` from the release zip
4. Copy `f/skulls` from the release zip

# Configuration files

## description.ext
1. Change `fa3_version[] = {3,5,6};` to `fa3_version[] = {3,5,7};`
2. Add the following at the bottom of the file
```
// F3 - Custom sounds configuration

class CfgSounds
{
	sounds[] = {};
	#if __has_include("f\skulls\f_skullsSounds.hpp")
		#include "f\skulls\f_skullsSounds.hpp"
	#endif
	// You can add custom sound classes after this line
};
```
3. Find `class f_param_weather` and replace between it and `class f_param_fog` with:
```
	class f_param_weather
	{
		title = "$STR_f_param_weather";
		values[] = {0,1,2,3,4,5,6,7,8,9,10,11};
		texts[] = {$STR_f_param_weather_Option0,$STR_f_param_weather_Option1,$STR_f_param_weather_Option2,$STR_f_param_weather_Option3,$STR_f_param_weather_Option4,$STR_f_param_weather_Option5,$STR_f_param_weather_Option6,$STR_f_param_weather_Option7,$STR_f_param_weather_Option8,$STR_f_param_weather_Option9,$STR_f_param_weather_Option10,$STR_f_param_weather_Option11};
		default = 11;
	};
```
4. Find `class f_param_timeOfDay` then the `};` on it's own line (~L#223) after that. Add the following:
```
	class f_param_timeOfYear
	{
		title = "$STR_f_param_timeOfYear";
		values[] = {0,1,2,3,4};
		texts[] = {$STR_f_param_timeOfYear_Option0,$STR_f_param_timeOfYear_Option1,$STR_f_param_timeOfYear_Option2,$STR_f_param_timeOfYear_Option3,$STR_f_param_timeOfYear_Option4};
		default = 4;
	};

// F3 - Special Effects Parameters
// Credits and documentation: https://github.com/folkarps/F3/wiki

	class f_param_gruntBirthdayParty
	{
		title = "Grunt Birthday Party";
		values[] = {0,1,2};
		texts[] = {"Off","Player deaths only","All"};
		default = 0;
	};
```

## init.sqf
Add the following to the bottom of `init.sqf`:
```
// F3 - Commander's Override and FCS failure
// Credits and documentation: https://github.com/folkarps/F3/wiki

// [vehicleName] call f_fnc_fcsInit;
// { _x call f_fnc_fcsInit; } forEach [vehicle1,vehicle2,vehicle3];

// ====================================================================================

// F3 - Driver's Brake Override
// Credits and documentation: https://github.com/folkarps/F3/wiki

[] spawn f_fnc_brakeOverride;

// ====================================================================================

// F3 - Skulls
// Credits and documentation: https://github.com/folkarps/F3/wiki

[] spawn f_fnc_skullsInit;

//

// F3 - Radio Channels
// Credits and documentation: https://github.com/folkarps/F3/wiki
// True to split channels by radio backpack type. Else one channel for all.
// Optional second parameter (number): limit the channel count to this number. This frees up space for any other custom channels. Defaults to 10 (max) if not set, or 1 (minimum) if channels not split.
// You can also tag a specific unit or vehicle for access to specific channels by setting a variable on them:
// _unit setVariable ["f_var_radioChannelsObjectSpecific",[1,2,3],true];

// This component is enabled by default and it's recommended to leave it enabled. The default configuration provides an in-game CC-like function and prevents issues with reslotted players and the Direct channel.

[false] spawn f_fnc_radioChannels;

// If you are creating other custom channels, you must wait for F3 Radio Channels to finish to avoid conflicts:
//  waitUntil {(!isNil f_var_radioChannelsUnified)}

// 
```

## stringtable.xml
1. Copy/replace `stringtable.xml` from the release zip