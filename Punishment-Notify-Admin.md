# Function
**A3A_fnc_punishment_notifyAdmin**

# Description
Sends a one-time notification to any admin that someone has being found guilty of FF.

# Scope
`<GLOBAL>` Execute on all players.

# Environment
`<ANY>`

# Parameters
`<OBJECT>` The detainee that that is mentioned in the message.

# Returns
`<BOOLEAN>` `true` if it hasn't crashed; `nil` if it has crashed.

# Examples
	[_detainee] remoteExec ["A3A_fnc_punishment_notifyAdmin",0,false];
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 29 May 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>