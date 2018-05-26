|||
| --- | --- |
| File location | [f\\FTMemberMarkers\\](../tree/master/f/FTMemberMarkers) | 
| Enabled by default? | Yes |
| Enable/Disable in | init.sqf |
| Runs on | Client |

The Fire Team Member Markers component adds small color-coded markers to the map that show the positions of all members of the player's group. This allows players to keep track of group members without having to depend on Arma's default unit marker system.

## Usage

<img align="RIGHT" height="190" src="https://i.imgur.com/gvUWed9.jpg">

To disable the Fire Team Member Markers, go to `init.sqf` and comment out the following line:

    // F3 - Fireteam Member Markers    
    // [] spawn f_fnc_SetLocalFTMemberMarkers;

Marker colors are automatically set to match each group's color teams. To change default color teams, see documentation on the [Color Team Component](Color-Teams).