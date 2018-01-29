|||
| --- | --- |
| File location | [f\safeStart](../tree/master/f/safeStart) |
| Enabled by default? | Yes |
| Enable/Disable in | init.sqf, description.ext |
| Runs on | server/client |

During the initial setup and planning phase of a mission, it may be helpful to prevent accidental friendly firing and team killing. 

This component works by preventing players from damaging each other via deleting projectiles produced by a player or player vehicle. In addition all players are set to invulnerable for that time. A timer will be displayed as a notification for all players during the start of a mission. The timer will count down until it reaches zero, then players will be able to resume firing.

