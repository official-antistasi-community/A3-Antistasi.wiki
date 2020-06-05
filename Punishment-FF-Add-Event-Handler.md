# Function
**A3A_fnc_punishment_FF_addEH**

# Description
Adds EHs for Punishment FF check.<br/>
This is the default entry point for the Punishment Module.<br/>
Nothing else should be called from Antistasi.<br/>

# Scope
`<LOCAL>` Execute on player you wish to assign EH to.

# Environment
`<ANY>`

# Parameters
`<OBJECT>` If adding EH to AI, passing a reference is required: Otherwise vanilla EH will be added to the machine it's local on.

# Returns
`<BOOLEAN>` `true` if it hasn't crashed; `false` if tkPunish is disabled; `nil` if it has crashed.

# Examples
	call A3A_fnc_punishment_FF_addEH;          // Recommended to add to "onPlayerRespawn.sqf","initPlayerLocal.sqf"
	[petros] call A3A_fnc_punishment_FF_addEH; // For AI
	[cursorObject] remoteExec ["A3A_fnc_punishment_FF_addEH",cursorObject,false]; // On cursorTarget (Undefined behaviour)
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 3 June 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>