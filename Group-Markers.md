|||
| --- | --- |
| File location | [f\groupMarkers\\](../tree/master/f/groupMarkers) |
| Enabled by default? | Yes |
| Enable/Disable in | init.sqf|
| Runs on | Client |

The Group Markers component allows players to track the positions of other groups through self-updating markers on the map. Markers can also be created for specific important units, such as medics. These markers are customizable and can only be seen by players of the same faction by default. This feature lets players know where other groups are for IFF, and also allows command elements to track how a mission is progressing.

## Usage

<img src="https://i.imgur.com/fvDHJ7I.jpg" align="right" width="290"/>

Group Markers are enabled by default, and are set up to display the positions of all default groups to their allies. To disable all markers, open `init.sqf` and comment out or delete the following line:

    f_script_setGroupMarkers = [] execVM "f\groupMarkers\f_setLocalGroupMarkers.sqf";

Group markers update every several seconds and are attached to each group's current leader, or to the unit for specialist markers. Note that this is based on each player's in-game knowledge of the group's state; if a leader dies but a player unit doesn't "know" about it, the marker will stick to that leader's body until the player's knowledge is updated. If all units in a group die, the marker will stay on the map but will stop updating.

In terms of configuration, the Group Marker component consists of two parts, the functions that spawn and keep track of the markers, and the default set of configuration files that define markers for default groups and units. 

## Group Marker Functions

Group markers can be created using one of two functions. `f_fnc_localGroupMarker` creates markers for groups, while `f_fnc_localSpecialistMarker` creates markers for individual units. These two functions have the same format:

    [unit or group, marker type, marker text, marker color, group ID] spawn f_fnc_functionName;

For example:

    ["GrpAAF_CO",_hq, "CO", "ColorYellow","AAF CO -"] spawn f_fnc_localGroupMarker;
    ["UnitAAF_CO_M",_med, "COM", "ColorBlack",""] spawn f_fnc_localSpecialistMarker;

The first parameter is the name of the group or unit as a string. This is the variable name, which can be found and set by double clicking on the unit or group in the editor. Do not use the Role Description or Callsign by accident; these will not work.

The second parameter is the marker type, which defines the image used for the marker. This can be any marker type defined in [CfgMarkers](https://community.bistudio.com/wiki/cfgMarkers#ArmA_3). If you are modifying the default config files, several common markers are stored as variables for convenience's sake, which can be viewed [below](#marker-types).

The third parameter is the text that is displayed next to the marker. Generally, this should be an abbreviation for the group name.

The fourth parameter is the marker color, as defined by [Arma's marker system](https://community.bistudio.com/wiki/CfgMarkerColors_Arma_3#CfgMarkerColors). Generally, this looks something like the word "Color" plus a color name (eg `"ColorBrown"`).

The fifth parameter is the Group ID. This is used by the setGroupID component, but is stored in the unified groupData file along with the marker information. This parameter should be an alphanumeric string, e.g. "NATO CO -". It is displayed as the group's "callsign", in F3 nametags, the ORBAT notes briefing tab, and when a unit from that group sends a text message in side chat. This parameter should be left as an empty string ("") for unit specialist markers.

You can call these functions from anywhere, not just in the default config files. For example, you could have group markers spawn based on a trigger instead of at the start of the mission. When you invoke thse functions, make sure to `spawn` them. If you `call` them, they will not work.

### Examples

Below are some examples. Most of these are using the marker variables defined in the default configs; if you use these functions outside of those configs, use the actual marker types instead.

      // default marker for the CO group
      ["GrpNATO_CO",_hq, "CO", "ColorYellow", "NATO CO -"] spawn f_fnc_localGroupMarker;

      // modified marker for the Deputy Commander group
      // The marker will now use a support image, say 2IC (2nd in Command) instead of DC, and be colored grey instead of yellow
      ["GrpNATO_DC",_sup, "2IC", "ColorGrey", "NATO 2IC -"] spawn f_fnc_localGroupMarker; group
      
      // custom marker for the NATO JTAC unit
      ["UnitNATO_CO_JTAC", _rec, "JTAC", "ColorRed", ""] spawn f_fnc_localSpecialistMarker;
      
      // group marker for a custom IDAP group.
      ["IdapGroup", _med, "Survivors", "ColorCIV", "IDAP Survivors -"] spawn f_fnc_localGroupMarker;
    
      // custom marker for our own VIP unit, using an unusual marker type
      ["myVIP", "loc_Church", "VIP", "ColorWhite", ""] spawn f_fnc_localSpecialistMarker;

Remember, use `f_fnc_localGroupMarker` for groups and `f_fnc_localSpecialistMarker` for units. If you use the wrong function, the marker will not work properly.

## Changing the Default Config

The F3 template comes with group markers for the default groups included in the mission file. These default configs are defined in a unified file in `f\groupMarkers`: `fn_groupData.sqf`. This file defines group markers for all factions, split into one section for markers visible to each faction. Notice that the group data in this file does not include the function calls. For all groups mentioned in `fn_groupData.sqf`, the functions are automatically called when the defined arrays are passed on to `f_setLocalGroupMarkers.sqf`.

The faction marker set to display to the player is determined in `f_setLocalGroupMarkers.sqf`, which then refers to the arrays defined in `fn_groupData.sqf`. `f_setLocalGroupMarkers.sqf` can detect the player's faction based on both vanilla faction names and F3's readable faction aliases.

    // Markers seen by players in NATO, NATO (Pacific), & NATO (Woodland) slots.

    if (_unitfaction in ["blu_f","blu_t_f","blu_w_f","nato","natopacific","natowoodland"]) then {
    
      _groups = f_var_groupData_blufor_nato;
    
    };
    
    // ====================================================================================

We can make changes to the `if` statement. This statement is what prevents players from seeing markers from other factions, as it will prevent the marker code from running if the player is not part of the correct faction. We can change this if condition to make factions use different marker sets, or add new factions such as Global Mobilization factions.

    // let's change it so blu_g_f (FIA) can see NATO markers
    
    if (_unitfaction in ["blu_f","nato","blu_g_f","fia"]) then {
    
      _groups = f_var_groupData_blufor_nato;
    
    };

We can also use a special combined array that F3 automatically generates to show all marker sets to a faction.

    // MARKERS: BLUFOR > NATO
    // Markers seen by players in NATO, NATO (Pacific) & NATO (Woodland) slots.

    if (_unitfaction in ["blu_f","blu_t_f","blu_w_f","nato","natopacific","natowoodland"]) then {
    
      _groups = f_var_groupData_all;
    
    };
    
    // ====================================================================================

## Reference

### Marker Types

|Name|Description|
|--  |    --     |
|_hq | Command |
|_ft | Fire Team|
|_sup| Support |
|_lau| Launcher |
|_mor| Mortar |
|_eng| Engineer |
|_ifv| IFV/APC |
|_tnk| Tank|
|_rec| Recon |
|_hel| Helicopter|
|_pla| Plane |
|_art| Artillery|
|_aa | AA|
|_med| Medic|
|_uav| UAV |

