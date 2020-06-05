# Function
**A3A_fnc_punishment_FF**

# Description
Checks if incident reported is indeed a rebel Friendly Fire event.<br/>
Refer to A3A_fnc_punishment.sqf for actual punishment logic.<br/>
>NOTE: Collisions are a guaranteed exemption, logged but with no notification for the victim.<br/>
>NOTE: When called from an Hit type of EH, use Example 2 in order to detect collisions.<br/>

# Scope
`<LOCAL>` Execute on player you wish to verify for FF. (For 'BIS_fnc_admin' and 'isServer').

# Environment
`<ANY>`

# Parameters
1. ### Simple Friendly Fire Check
`<OBJECT>` Player that is being verified for FF.<br/>
`<NUMBER>` The amount of time to add to the players total sentence time.<br/>
`<NUMBER>` Raise the player's total offence level by this percentage. (100% total = Ocean Gulag).<br/>
`<OBJECT>` `[OPTIONAL]` The victim of the player's FF.<br/>

2. ### Friendly Fire Check With Collisions
`<ARRAY<OBJECT,OBJECT>>` Suspected instigator and source/killer returned from EH. The unit that caused the damage is collisions is the source/killer.<br/>
`<NUMBER>` The amount of time to add to the players total sentence time.<br/>
`<NUMBER>` Raise the player's total offence level by this percentage. (100% total = Ocean Gulag).<br/>
`<OBJECT>` `[OPTIONAL]` The victim of the player's FF.<br/>

# Returns
`<STRING>` Either an exemption type or `"PROSECUTED"`.

# Examples
### 1. Simple Friendly Fire Check
	[_instigator, 20, 0.34, _unit] remoteExec ["A3A_fnc_punishment_FF",_instigator,false]; // How it should be called from another function.
	// Unit Tests:
	[player, 0, 0, objNull] call A3A_fnc_punishment_FF;             // Test self with no victim
	[player, 0, 0, cursorObject] call A3A_fnc_punishment_FF;        // Test self with victim
	[player,"forgive"] remoteExec ["A3A_fnc_punishment_release",2]; // Self forgive all sins

### 2. Friendly Fire Check With Collisions
	[[_instigator,_source], 20, 0.34, _unit] remoteExec ["A3A_fnc_punishment_FF",[_instigator,_source] select (isNull _instigator),false]; // How it should be called from an EH.
	// Unit Tests:
	[[objNull,player], 0, 0, objNull] call A3A_fnc_punishment_FF;      // Test self with no victim
	[[objNull,player], 0, 0, cursorObject] call A3A_fnc_punishment_FF; // Test self with victim
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 29 May 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>