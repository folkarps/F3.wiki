|||
| --- | --- |
| File location | [f\removeBody](../tree/master/f/removeBody)|
| Enabled by default? | Yes |
| Enable/Disable in | init.sqf |
| Runs on | Server |

In order to improve performance in large missions, a common technique is to remove dead bodies from the battlefield. 
This is accomplished by adding an event handler to each unit: 
when the unit is killed, a script is run that will pause for a certain amount of time, then delete the body. 
The Automatic Body Removal component automatically adds such an event handler to all non-player units in the mission. 

## Usage

By default, this component is configured to remove all dead bodies 180 seconds (3 minutes) after the unit has been been killed. This is defined in the variable `f_removeBodyDelay`. 

The default minimal distance a dead body needs to have to a player before it is removed is 500 metres. It is defined in the variable `f_removeBodyDistance`. 

To change these defaults find these variables in the file `init.sqf` and change the values accordingly.

### Excluding selected units

Because the gear on a dead body is also deleted, you may not want to apply this feature to some groups of soldiers (such as the players' group). To make a group exempt from this feature, and never delete its units' bodies open the file `init.sqf` and add the units that are not to be deleted to the array `f_doNotRemoveBodies`.

For example, to make the unit `UnitNO_CSL_SL` exempt from this feature, change the line to:
```sqf 
f_doNotRemoveBodies = [UnitNO_CSL_SL];
```

To make more than one group exempt, use commas to separate the group names:
```sqf
f_doNotRemoveBodies = [UnitNO_CSL_SL,UnitNO_C1_FTL,UnitNO_C2_FTL];
```

## Disabling

Open the file `init.sqf` and change the following line from
```sqf
[] execVM "f\removeBody\f_addRemoveBodyEH.sqf";
```
to 
```sqf
//[] execVM "f\removeBody\f_addRemoveBodyEH.sqf";
```

## Tips
* This script will not automatically add the eventhandler to units that have been created dynamically during a mission (for example by using a script). However, it is able to distinguish between units that have already been processed by it and you can simply run it again using the following code:
```sqf
[] execVM "f\removeBody\f_addRemoveBodyEH.sqf";
```
It will add the eventhandler only to those units that were not present when the script was run the first time. 
