# Function
**A3A_fnc_punishment_oceanGulag**

# Description
Creates a surfboard in a random pos 100m from the corner.<br/>
Moves the detainee onto the surfboard.<br/>

# Scope
`<SERVER>` Execute on server.

# Environment
`<ANY>`

# Parameters
`<STRING>` The UID of the detainee being sent to Ocean Gulag.

# Returns
`<BOOLEAN>` `true` if it hasn't crashed; `false` if invalid params; `nil` if it has crashed.

# Examples
	[_detainee,"add"] call ["A3A_fnc_punishment_oceanGulag",2,false];
	[_detainee,"remove"] call ["A3A_fnc_punishment_oceanGulag",2,false];
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 3 June 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>