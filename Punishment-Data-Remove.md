# Function
**A3A_fnc_punishment_dataRem**

# Description
1. Removes specified keys in a UID entry;
2. Removes an entire UID entry from _punishment_dataNamespace.

# Scope
`<ANY>`

# Environment
`<ANY>`
# Parameters
1. ### Remove the specified key
`<STRING>` UID of entry.
`<ARRAY<STRING>>` List of keys to remove.

2. ### Remove entire UID
`<STRING>` UID to remove.
`<ARRAY>` Empty array.

# Returns
`<BOOLEAN>` `true` if it hasn't crashed; `false` is invalid params; `nil` if it has crashed.

# Examples
	private _keys = ["test","420"];
	private _UID = "123";
	[_UID,_keys] call A3A_fnc_punishment_dataRem; // Removes keys "test" and "frost" in UID "123"
	[_UID,[]] call A3A_fnc_punishment_dataRem;    // Removes UID "123" and all it's keys from _punishment_dataNamespace
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 27 May 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>