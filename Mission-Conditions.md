|||
| --- | --- |
| File location | [ f\missionConditions](../tree/master/f/missionConditions/) |
| Enabled by default? | Yes |
| Enable/Disable in | init.sqf/description.ext |
| Runs on | (Server, client, server/client) |

In order to allow different time and weather conditions to be selected each time the mission is played, the Mission Conditions Selector component provides four selectors on the mission parameters screen: 
* Weather
* Override Fog
* Override Wind
* Time of Day

## Available conditions
By default, the following time of day options are available: 

| Option | Time of Day |
| --- | --- |
| 0 | Dawn |
| 1 | Early Morning |
| 2 | Morning |
| 3 | Noon |
| 4 | Afternoon |
| 5 | Evening |
| 6 | Dusk |
| 7 | Night |
| 8 | Use mission setting (default) |

| Option | Weather |
| --- | --- |
| 0 | Clear |
| 1 | Cloudy |
| 2 | Mostly Cloudy |
| 3 | Overcast |
| 4 | Foggy |
| 5 | Showers |
| 6 | Light Rain |
| 7 | Heavy Rain |
| 8 | Storm |
| 9 | Light Snow |
| 10 | Heavy Snow |
| 11 | Use mission setting (default) |

| Option | Fog Override |
| --- | --- |
| 0 | No Fog |
| 1 | Light Fog |
| 2 | Heavy Fog |
| 4 | Use mission setting (default) |

| Option | Wind Override |
| --- | --- |
| 0 | No Wind |
| 1 | Light Wind |
| 2 | Heavy Wind |
| 4 | Use mission setting (default) |

## Changing the default selections

Open the file description.ext, look for the following lines, and change the value of `default` to the desired option number (see table above). 

### Time of Day

```sqf
class f_param_timeOfDay
{
...
 default = 8;
...
};
```

### Weather

```sqf
class f_param_weather
{
...
 default = 9;
...
};
```

### Override Fog

```sqf
class f_param_fog
{
...
 default = 4;
...
};
```

### Override Wind

```sqf
class f_param_wind
{
...
 default = 4;
...
};
```

## Changing mission conditions while the mission is running

You can use the Mission Conditions Selector component to change any condition in a running mission. In a multiplayer environment you can safely call all of the functions on either all clients or only the server. 

### Changing the weather during a mission

To change the weather during a mission use this command:
```sqf
[0,0] call f_fnc_setWeather;
```
The first value selects the desired weather conditions option (see table above). The second value control how many seconds it will take to transition to the new weather conditions.

**Note**: If you do not add a second value the weather will change instantly but players will notice severe lag. A value of 0 will cause the weather to change in a very short period of time.

**Note**: It is recommended to execute this command only on the server. 

### Changing the fog during a mission

To change the fog during a mission use this command:
```sqf
[0,0] call f_fnc_setFog;
```
The first value selects the desired fog option (see table above). The second value control how many seconds it will take to transition to the new fog option.

**Note**: It is recommended to execute this command only the server.
Changing the wind during a mission

### To change the wind during a mission use this command:
```sqf
[0,0] call f_fnc_setWind;
```
The first value selects the desired wind option (see table above). The second value control how many seconds it will take to transition to the new fog option.

**Note**: It is recommended to execute this command only the server.

### Changing the time of day during a mission

To change the time of day during a mission use this command:
```sqf
[0] call f_fnc_setDate;
```
The first value selects the desired time of day option (see table above. The function will automatically display a transition screen and adjust day, month and year if necessary.

**Note**: This command will only work if executed on the server. It will automatically set the correct values for all connected clients.

## How to disable

Open the file `description.ext` and look for the code segment entitled:
```sqf
// F3 - Mission Conditions Selector
```
Delete or comment everything from the above line (including the line itself), to the next instance of:
```sqf
// ===================================================================
```
Open the file `init.sqf` and comment out the following line:
```sqf
f_script_setMissionConditions = [] execVM "f\missionConditions\f_setMissionConditions.sqf";
```

When disabling this component, the mission conditions that are set in the editor will be used.