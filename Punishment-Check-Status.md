# Function
**A3A_fnc_punishment_checkStatus**

# Description
Checks if the UID is should be in ocean gulag. If guilty, player is punished.

# Scope
`<SERVER>` Execute on server.

# Environment
`<ANY>`

# Parameters
`<STRING>` If adding EH to AI, passing a reference is required: Otherwise vanilla EH will be added to the machine it's local on.

# Returns
`<BOOLEAN>` True if hasn't crashed; False if tkPunish is disabled; nothing if it has crashed.

# Examples
	[_UID] remoteExec ["A3A_fnc_punishment_checkStatus",2,false];
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 28 May 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>