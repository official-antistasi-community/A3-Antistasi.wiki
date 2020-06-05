# Function
**A3A_fnc_punishment_release**

# Description
Releases a detainee from his sentence if he is incarcerated.
Forgives all punishment stats.

# Scope
`<SERVER>` Execute on server.

# Environment
`<ANY>`

# Parameters
`<OBJECT>` The detainee.<br/>
`<STRING>` Who is calling the function. All external calls should only use `"forgive"`.<br/>

# Returns
`<BOOLEAN>` `true` if it hasn't crashed; `false` if invalid params; `nil` if it has crashed.

# Examples
	[cursorObject,"forgive"] remoteExec [A3A_fnc_punishment_release,2]; // Forgive all sins and release from Ocean Gulag.
<br/>

***
_Author: Caleb Serafin_<br/>
_Date Updated: 29 May 2020_<br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_<br/>