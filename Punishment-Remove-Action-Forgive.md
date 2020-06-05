# Function
**A3A_fnc_punishment_removeActionForgive**

# Description
Removes action from the Admin to forgive the detainee.<br/>
Removes action from the detainee to refresh the Admin's action.<br/>

# Scope
`<GLOBAL>` Execute on all players.

# Environment
`<ANY>`

# Parameters
`<OBJECT>` The detainee that the actions pertains to.

# Returns
`<BOOLEAN>` `true` if it hasn't crashed; `nil` if it has crashed.

# Examples
	[_arguments] remoteExec ["A3A_fnc_punishment_removeActionForgive",0,false];
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 29 May 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>