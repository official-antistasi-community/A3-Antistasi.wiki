# Function
**A3A_fnc_punishment**

# Description
Punishes the player given for FF.<br/>
Doesn't do the checking itself, refer to A3A_fnc_punishment_FF.<br/>

# Scope
`<ANY>`

# Environment
`<ANY>`

# Parameters
`<OBJECT>` Player that is being verified for FF.<br/>
`<NUMBER>` The amount of time to add to the players total sentence time.<br/>
`<NUMBER>` Raise the player's total offence level by this percentage. (100% total = Ocean Gulag).<br/>
`<OBJECT>` `[OPTIONAL]` The victim of the player's FF.<br/>

# Returns
`<STRING>` Either a exemption type or return from fn_punishment.sqf.

# Examples
	[_instigator,_timeAdded,_offenceAdded,_victim] remoteExec ["A3A_fnc_punishment",2,false]; // How it should be called from another A3A_fnc_punishment_FF.
	// Unit Tests:
	[cursorObject, 0, 0] remoteExec ["A3A_fnc_punishment",2];                                 // Ping with FF Warning
	[cursorObject,120, 1] remoteExec ["A3A_fnc_punishment",2];                                // Punish, 120 additional seconds
	[player,10, 1] remoteExec ["A3A_fnc_punishment",2];                                       // Test Self Punish, 10 additional seconds
	// Function that goes hand-in-hand
	[cursorObject,"forgive"] remoteExec [A3A_fnc_punishment_release,2]; // Forgive all sins
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 29 May 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>