|||
| --- | --- |
| File location | [f\\assignGear\\f_assignGear_AI.sqf](../../blob/master/f/assignGear/f_assignGear_AI.sqf) |
| Enabled by default? | No |
| Enable/Disable in | init.sqf |
| Runs on | Server |

The Assign Gear AI script allows you to easily equip AI units using the [Assign Gear component](Assign-Gear). This saves you the effort of assigning gear to individual AI units while also taking advantage of the features provided by Assign Gear.

## Using Assign Gear AI

The Assign Gear AI script can be used in two ways. If you want it to just affect every AI unit in the mission, go into `init.sqf` and uncomment the following line:

    [] execVM "f\assignGear\f_assignGear_AI.sqf";

This will go through every non-player unit in the mission and give them gear based on unit faction and class, except for those that have already been assigned gear through Assign Gear. Note that this will only affect units present in the mission file itself; to equip units spawned through scripts, use Assign Gear AI's alternate syntax.

    [AI_unit1, AI_unit2, AI_unit3] execVM "f\assignGear\f_assignGear_AI.sqf";
    // or
    _arrayOfUnits execVM "f\assignGear\f_assignGear_AI.sqf";

This will run Assign Gear AI on the provided array of units, assigning appropriate gear to each.

Note that Assign Gear AI staggers assignment of gear for performance reasons, and may take a minute or two to equip large numbers of units.

## Configuring Assign Gear AI

Assign Gear AI uses the [Assign Gear config files](Assign-Gear) to determine the actual equipment given to a unit of a specific faction and class. For more information on changing these assignments, see the [Assign Gear wiki page](Assign-Gear).

Additionally, Assign Gear AI offers several configuration options to give you better control over how AI get equipped.

### Associating Assign Gear Classes with Unit Classes

Assign Gear uses [unit types](Assign-Gear#assign-gear-classes) to determine the type of gear that should be assigned to a given unit. Assign Gear AI works by associating these types with Arma unit classes. For example, the Autorifleman unit type in Arma has a classname like `B_Soldier_AR_F`; Assign Gear AI associates this with the `"ar"` Assign Gear class.

These associations are set by the `_unitClasses` variable in `f\assignGear\f_assignGear_AI.sqf`. To create new associations or to edit the default associations, simply edit this array variable. For example, to associate the NATO Rangemaster unit with the Assign Gear Rifleman class, edit `_unitClasses` as follows:

    // The unit classes and their corresponding F3 Assign Gear Component type
    _unitClasses = [
      ["_colonel_",     "co"],
      ["_sl_",          "dc"],
    
      // ...
    
      ["_RangeMaster_", "r"],
    
      // ...
    
    ];

This would tell Assign Gear AI to give any unit class containing `_RangeMaster_` rifleman gear. For example, this would match `B_RangeMaster_F` and `O_Rangemaster_F`, but not `B_Soldier_F`. Arma class names can be found through the editor, the config viewer, or through various online resources.

### Setting a Default Class

By default, Assign Gear AI will ignore unit with classes that aren't in `_unitClasses`. For example, the NATO Rangemaster unit is not in the default `_unitClasses` array, so it would be left with its default gear.

You can override this behavior and set a default class that will be used for all unrecognized units. This is done by setting the `_defaultClass` variable in `f\assignGear\f_assignGear_AI.sqf`.

    // The default gear type picked when no corresponding entry is found in the _unitClasses array
    // Set _defaultclass to "" to let these units keep their default gear
    _defaultclass = "div";

The above code, for example, would give all unrecognized unit types diver gear.

Be careful with this feature! It can be easy to unintentionally give the wrong gear to units that would otherwise be ignored. If you're not careful, you might end up giving guns to your `Rifleman (Unarmed)`s!

### Excluding Factions from Assign Gear AI

It is possible to exclude factions from Assign Gear AI by editing the `_excludeFactions` variable in `f\assignGear\f_assignGear_AI.sqf`. Units from excluded factions will be ignored by Assign Gear AI, leaving them with default gear. This is useful if you're using the global version of the script and only want to customize the gear of some factions.

    // The factions that should be ignored
    _excludeFactions = ["civ_f","blu_gen_f","opf_f"];
    // Other factions:
    //["blu_f","blu_t_f","opf_f","opf_t_f","ind_f","ind_c_f","blu_g_f","opf_g_f","ind_g_f"

By default, civilians (`"civ_f"`) and gendarmes (`"blu_gen_f"`) are ignored by Assign Gear AI. The above code would also exclude CSAT (`"opf_f"`).