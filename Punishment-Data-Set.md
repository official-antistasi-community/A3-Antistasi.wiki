# Function
**A3A_fnc_punishment_dataSet**

# Description
Sets values of specified keys in a UID entry;

# Scope
`<ANY>`

# Environment
`<ANY>`

# Parameters
`<STRING>` UID of entry.
`<ARRAY<KEYPAIR>>`  List of key pairs; KEYPAIR=[Name`<STRING>`,Value`<ANY>`].

# Returns
`<BOOLEAN>` `true` if it hasn't crashed; `false` is invalid params; `nil` if it has crashed.

# Examples
	private _keyPairs = [ ["test","frost"], ["420",69], ["bob","ban"] ];
	private _UID = "123";
	[_UID,_keyPairs] call A3A_fnc_punishment_dataSet; // In UID "123": Sets values of key "test" to "frost" and "420" to 69
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 27 May 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>