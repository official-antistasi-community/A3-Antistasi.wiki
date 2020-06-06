# Folder
**Punishment**

# Summary of Module
Over-engineered FF punishment automation.<br/>
Easy plug-n-Play addition into projects.<br/>
Throw `call A3A_fnc_punishment_FF_addEH;` into whatever init you like! (See function for details on AI usage)<br/>

* Adds EHs for Punishment FF check.
* Creates a hash table namespace for punishment data storage.
* Checks if a grenade or an explosive has been created near Petros.
* Confirms if the damage or shot reported is a FF event.
* Places the guilty player onto a surfboard randomly within 100m from the corner.
* Sends a one-time notification to any admin that someone has being found guilty of FF.
* Adds an action to the Admin's mobile device to forgive the player.

# Functions
**class Punishment** <br/>
* punishment _Force punish, no questions._
* punishment_addActionForgive
* punishment_checkStatus
* punishment_dataGet
* punishment_dataRem
* punishment_dataSet
* punishment_dataNamespace
* punishment_FF
* punishment_FF_checkNearHQ
* punishment_FF_addEH _Recommended entry point._
* punishment_notifyAdmin
* punishment_oceanGulag
* punishment_release _Forgive & release._
* punishment_removeActionForgive
* punishment_sentence_client
* punishment_sentence_server

# Scope
Scans for FF between rebel players and Petros. (Petros is never guilty; Petros rightfully shot you.)

# Environment
Multiplayer with `tkPunish` enabled

# Popular Console Commands
### Ping cursorObject with FF Warning
	[cursorObject, 0, 0] remoteExec ["A3A_fnc_punishment",2];
### Punish cursorObject, 120 additional seconds
	[cursorObject,120, 1] remoteExec ["A3A_fnc_punishment",2];
### Test Self Punish, 10 additional seconds
	[player,10, 1] remoteExec ["A3A_fnc_punishment",2];
### Forgive all sins of cursorObject
	[cursorObject,"forgive"] remoteExec [A3A_fnc_punishment_release,2];

<br/>

***
_Author: Caleb Serafin_ <br/>
_Date Updated: 05 June 2020_ <br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_