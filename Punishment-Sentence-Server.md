# Function:
**A3A_fnc_punishment_sentence_server**

# Description:
Organises the sentence and addActions of the detainee.<br/>
Includes timer and release mechanism.<br/>
Will release on remote sentence release time shorting.<br/>

# Scope:
`<SERVER>` Execute on server.

# Environment:
`<SCHEDULED>` For suspensions.

# Parameters:
`<STRING>` The UID of the detainee being sent to Ocean Gulag.<br/>
`<NUMBER>` The time the detainee will be imprisoned.<br/>

# Returns:
`<BOOLEAN>` `true` if it hasn't crashed; `false` if invalid params; `nil` if it has crashed.

# Examples:
	[_detaineeUID,_timeTotal] remoteExec ["A3A_fnc_punishment_sentence_server",2,false];
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 3 June 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>