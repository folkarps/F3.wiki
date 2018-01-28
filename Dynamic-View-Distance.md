|||
| --- | --- |
| File location | [f\dynamicViewDistance](../tree/master/f/dynamicViewDistance) |
| Enabled by default? | Yes |
| Enable/Disable in | init.sqf |
| Runs on | client |

The view distance used by a player can have a dramatic effect on two aspects of ArmA 3:
* **Performance**: high view distances will cause low-powered graphics cards to really struggle, and result in poor FPS; low view distances have the opposite effect.
* **Player effectiveness**: a low view distance will hinder the effectiveness of a player in the role of fast jet pilot, whereas for a player in an infantry role this would not be an issue.

The Dynamic View Distance component allows the mission designer to set a standard view distance for all players, with special view distances for players in the roles of pilots or gunners for helicopters and fixed-wing aircraft, or commanders, drivers and gunners in tanks. The component automatically switches a player's view distance to the appropriate value, depending on whether they are in a pilot / gunner / commander / driver / cargo slot.

For example, a player's view distance will be normal when they are standing on the ground next to a fast jet, but will be changed to a special value the moment they get into the pilot seat – and then changed back to normal when they dismount again. 

## Usage

### Default view distances

### Changing default view distances

### Changing the view distances of vehicle passengers


