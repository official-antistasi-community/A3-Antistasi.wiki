# Function
**A3A_fnc_punishment_sentence_client**

# Description
Controls the client side UI for punishment sentences.

# Scope
`<LOCAL>` Execute on detainee to use his processing power.

# Environment
`<SCHEDULED>`

# Parameters
`<OBJECT>` The detainee in Ocean Gulag.
`<NUMBER>` The time left until detainee is released.

# Returns
`<BOOLEAN>` `true` after 5 seconds if it hasn't crashed; `nil` if it has crashed.

# Examples
	[_detainee,_timeLeft] remoteExec ["A3A_fnc_punishment_sentence_client",_detainee,false];
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 29 May 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>