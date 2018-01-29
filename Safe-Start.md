|||
| --- | --- |
| File location | [f\safeStart](../tree/master/f/safeStart) |
| Enabled by default? | Yes |
| Enable/Disable in | init.sqf, description.ext |
| Runs on | server/client |

During the initial setup and planning phase of a mission, it may be helpful to prevent accidental friendly firing and team killing. 

This component works by preventing players from damaging each other via deleting projectiles produced by a player or player vehicle. In addition all players are set to invulnerable for that time. A timer will be displayed as a notification for all players during the start of a mission. The timer will count down until it reaches zero, then players will be able to resume firing.

## Modifying the timer's values

Open the file `description.ext`, look for the following lines:
Open `description.ext` and find the following text:
```sqf
class f_param_mission_timer
{
    title = "$STR_f_param_mission_timer";
    values[] = {0,1,2,3,4,5,6,7,8,9,10,15};
    texts[] = {"$STR_f_param_mission_timer_off","1","2","3","4","5","6","7","8","9","10","15"};
    default = 1;
};
```
### Changing the default timer value

In the above text, change the `default` value from `1` to any other value from the `values[]` array. 
This defines the number of minutes that the safe start is active.
Note that the values can only be integers (whole numbers).

**Note**: For more information on modifying parameters see: https://community.bistudio.com/wiki/Arma_3_Mission_Parameters

## Disabling

If you want to disable this component entirely, you can either set the `default` value to `0` (see above), or additionally comment out the entire block like this:
```sqf
//class f_param_mission_timer
//{
//    title = "$STR_f_param_mission_timer";
//    values[] = {0,1,2,3,4,5,6,7,8,9,10,15};
//    texts[] = {"$STR_f_param_mission_timer_off","1","2","3","4","5","6","7","8","9","10","15"};
//    default = 1;
//};
```
and also change the following line in `init.sqf`
```sqf
[] execVM "f\safeStart\f_safeStart.sqf";
```
to this:
```sqf
//[] execVM "f\safeStart\f_safeStart.sqf";
```
