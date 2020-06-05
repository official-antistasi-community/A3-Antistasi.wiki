# Function
**A3A_fnc_punishment_dataAdd**

# Description
1. Gets values of specified keys in a UID entry.
2. Gets all key pairs in a UID entry.
3. Gets all UID entries from _punishment_dataNamespace.

# Scope
`<ANY>`

# Environment
`<ANY>`

# Parameters 
1. ### Get keys' values
`<STRING>` UID of entry.<br/>
`<ARRAY<KEYPAIR>>` List of keys and defaults to fetch values from; KEYPAIR=[Name`<STRING>`,Value`<ANY>`].<br/>

2. ### Get key-pairs in UID
`<STRING>` UID to fetch all key pairs from.<br/>
`<ARRAY>` Empty array.<br/>

3. ### Get all UIDs in the namespace
`<STRING>` Empty string.<br/>
`<ARRAY>` Empty array.<br/>

# Returns
1. ### Get keys' values
`<ARRAY<ANY>>` List of all values requeued from specified UID.

2. ### Get key-pairs in UID
`<ARRAY<KEYPAIR>>` List of all Key pairs in specified UID.

3. ### Get all UIDs in the namespace
`<ARRAY<STRING>>` List of all UID entries in _punishment_dataNamespace.

* ### Defualt (Invalid Params):
`false`

# Examples
	private _keyPairs = [ ["test",0], ["420",0] ];
	private _UID = "123";
	[_UID,_keyPairs] call A3A_fnc_punishment_dataGet; // Return values from key "test" and "420" with default as 0, in UID "123"
	[_UID,[]] call A3A_fnc_punishment_dataGet;        // Return all [key,value]s in UID "123"
	["",[]] call A3A_fnc_punishment_dataGet;          // Return all UID strings
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 27 May 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>