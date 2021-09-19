## Basic Commands
These commands are single liners that do various things, mostly with Antistasi's functions.

### Teleport HQ Assets
Run as local. Teleports the relevant asset to your position.
```sqf
petros setPos (getPos player);
flagX setPos (getPos player);
mapX setPos (getPos player);
vehicleBox setPos (getPos player);
boxX setPos (getPos player);
fireX setPos (getPos player);
```

### Rebuild HQ at player location
Run as local. This teleports Petros to your position and then executes the "Build HQ" command.
```sqf
[getpos player] remoteExec ["A3A_fnc_createPetros", 2];
[] remoteExec ["A3A_fnc_buildHQ", 2];
```

### Force Commander
Both run as Local. The first one makes you the commander, the second makes the person you are looking at commander.
```sqf
[player] remoteExec ["A3A_fnc_makePlayerBossIfEligible", 2];
[cursorTarget] remoteExec ["A3A_fnc_makePlayerBossIfEligible", 2];
```

### Adding Temporary Members
Both run as local. First one adds yourself, second adds the person you are looking at.
```sqf
membersX pushBackUnique (getPlayerUID player); publicVariable "membersX";
call A3A_fnc_memberAdd;
```

### Force commander eligibility
Both run as local. First sets yourself eligible, second sets the person you are looking at.
```sqf
player setVariable ["eligible",true,true];
cursorTarget setVariable ["eligible",true,true];
```

### Resources and money
Both run as local. First adds x to your personal money, Second adds HR and Money to the faction. Replace x, HR, Money with the value you want to add. Negative numbers will subtract.
```sqf
[x] call A3A_fnc_resourcesPlayer;
//HR Money
[0,0] remoteExec ["A3A_fnc_resourcesFIA",2];
```

### Prestige / Aggro
Run as local. Adds the specified aggro amount (-100 to 100) to the aggression of the specified side, with falloff over the specified time in minutes.
Side must be **Occupants** or **Invaders**.
```sqf
[side, aggroAmount, aggroTime] remoteExec ["A3A_fnc_addAggression",2];
```

### Force update UI
Run as local. Forces the UI bar to update.
```sqf
[] spawn A3A_fnc_statistics;
```

### Nearest Marker
Run as local. Prints nearest marker in a hint on screen.
```sqf
["Nearest Marker", format ["%1",([markersX, player] call BIS_fnc_nearestPosition)]] call A3A_fnc_customHint;
```

### Flip Marker
Run as local. Changes the owner of a marker. Specify the marker to change and what side to give it to.

Markername is case-sensitive and needs to be given as a string "outpost_1".

Sides are: **Teamplayer**, **Invaders**, **Occupants**
```sqf
[side, markername] remoteExec ["A3A_fnc_markerChange", 2];
```

### Display Markername
Run as Local. Changes all markernames to their variable names.
```sqf
{
   _mrk = format ["Dum%1", _x];
   _mrk setMarkerTextLocal _x;
} forEach (outposts + seaports + airportsX + resourcesX + factories);
```

### City Support
Run as local. Change the support values of the closest city to you. Values can be negative, both gov and reb must be set to a number.
```sqf
[gov, reb, getPos player] remoteExec ["A3A_fnc_citySupportChange", 2];
```

### Start an attack
Run as server. Will start the process of selecting a target for an attack and attacking it for the given side (side can be Invaders or Occupants).
This might result in the other side counterattack and take something or four smaller attacks instead of one big attack mission.
```sqf
[side] spawn A3A_fnc_rebelAttack;
```

## Advanced Commands
### Spawn loot box
Run as local. Spawns a loaded, loading enabled, loot box the same way they spawn in outposts.
```sqf
_boxX = NATOAmmoBox createVehicle getPos Player;
[_boxX] spawn A3A_fnc_fillLootCrate;
_boxX call A3A_fnc_logistics_addLoadAction;
```

### Remove item from arsenal
Run as server. Removes the item, specified by classname, from the arsenal.
```sqf
private _arsenalTab = "rhs_weap_Izh18" call jn_fnc_arsenal_itemType;
[_arsenalTab,"rhs_weap_Izh18",-1] call jn_fnc_arsenal_removeItem;
```

### Remove Array of Items from arsenal
Run as server. Removes an Array of Items.
For Example: **UnlockedHandguns**
```sqf
{
   private _tab = _x call  jn_fnc_arsenal_itemType;
  [_tab,_x,-1] call jn_fnc_arsenal_removeItem;
} forEach someArrayOfTypes;
```

### Add initialRebelEquipment
Run as server. Adds all initialRebelEquipment again, for cases as mission started without ace, to add missing items.

**Not recommended to be used after switching between modsets.**
```sqf
{ [_x] call A3A_fnc_unlockEquipment } forEach initialRebelEquipment
```

### Group Cleaner
Run as server. Changes the interval of the group cleaner function.
```sqf
debug_cleanGroupDelay = 60;
```

### Force spawn Missions
Run local. Spawns a Mission if allowed by current conditions.
Marker/Locations is a String, its case-sensitive, use Markertext command or CitiesX to find Names.

Missions:

**A3A_fnc_LOG_Ammo Ammotruck** Outposts,

**A3A_fnc_LOG_Salvage** Seaports,

**A3A_fnc_LOG_Supplies** CitiesX,

**A3A_fnc_AS_Official** Airports,

**A3A_fnc_AS_Traitor** Towns,

**A3A_fnc_CON_Outpost** Outpost/Control Markers,

**A3A_fnc_DES_Vehicle** Airports,

**A3A_fnc_RES_Prisoners** Outposts,

**A3A_fnc_RES_Refugees** CitiesX,

```sqf
[["Marker/Locations"],"Mission"] remoteExec ["A3A_fnc_scheduler",2]
```

### JNL Position Grabber
Run as client. Finds the location on the model you are looking at, we use it for JNL hardpoint positions.
```sqf
_ins = lineIntersectsSurfaces [ 
  AGLToASL positionCameraToWorld [0,0,0], 
  AGLToASL positionCameraToWorld [0,0,1000], 
  player,objNull,true,1,"VIEW","NONE" 
 ]; modelAttachPos = cursorObject worldToModel (ASLtoAGL ((_ins select 0) select 0)); glueModel = cursorObject; modelAttachPos;
 
[gettext (configfile >> "CfgVehicles" >> (typeOf glueModel)  >> "model"), [[0, modelAttachPos, []]]];
```

### Other Useful Commands

### Repair Buildings
repairs the building that you are looking at.
```sqf
[cursorObject] remoteExec ["A3A_fnc_repairRuinedBuilding", 2]
```
repairs all buildings in the area of a marker.
```sqf
{ [_x, true] remoteExec ["A3A_fnc_repairRuinedBuilding", 2] } forEach (destroyedBuildings inAreaArray "marker")
```

### Vanilla Revive
Run as local, will revive you and remove any damage.
```sqf
player setDamage 0;
player setVariable ["incapacitated",false,true];
```
### Vanilla Stamina reset
run as local, will reset your Stamina
```sqf
[player, 0] remoteExec ["setFatigue", _0];
```

### Ace Revive
run as local, will fully heal you and revive if you were downed.
```sqf

[player, player] call ace_medical_treatment_fnc_fullHeal
```

### Regain Undercover (Player)
run as local allows you to go Undercover if you were reported. Will not allow your Vehicle to go Undercover again.
```sqf
player setVariable ["compromised", 0, true];
```

