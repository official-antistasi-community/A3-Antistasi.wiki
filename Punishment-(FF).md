# Punishment

Full path : A3-Antistasi/functions/Punishment <br/>
Parent : [functions](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Scripts-overview)

***

# Popular Console Commands
Ping cursorObject with FF Warning<br/>
	`[cursorObject, 0, 0, objNull, "This is just a Test. Please remain calm."] remoteExec ["A3A_fnc_punishment",2];`<br/>
Punish cursorObject, 120 additional seconds<br/>
	`[cursorObject,120, 1] remoteExec ["A3A_fnc_punishment",2];`<br/>
Test Self Punish, 10 additional seconds<br/>
	`[player,10, 1] remoteExec ["A3A_fnc_punishment",2];`<br/>
Forgive all sins of cursorObject & self<br/>
	`[getPlayerUID cursorObject,"forgive"] remoteExec ["A3A_fnc_punishment_release",2];`<br/>
	`[getPlayerUID player,"forgive"] remoteExec ["A3A_fnc_punishment_release",2];`<br/>
<br/>

# Summary
Scans for FF between rebel players and Petros. (Petros is never guilty; Petros rightfully shot you.)<br/>
Designed for Multiplayer use with parameter `tkPunish` enabled.<br/>
Throw `call A3A_fnc_punishment_FF_addEH;` into whatever object init you like! (See function for details on AI usage)<br/>

* Adds EHs for Punishment FF check.
* Creates a hash table namespace for punishment data storage.
* Checks if a grenade or an explosive has been created near Petros.
* Confirms if the damage or shot reported is a FF event.
* Places the guilty player onto a surfboard randomly within 100m from the corner.
* Sends a one-time notification to any admin that someone has being found guilty of FF.
* Adds an action to the Admin's mobile device to forgive the player.

# Functions
**class Punishment** <br/>
| Name | Description |
|-|-|
| outOfBounds | **_Kills player if they leaves the playable area._** |
| punishment | **_Force punish, no questions._** |
| punishment_addActionForgive | **_Detainee and Admin._** |
| punishment_checkStatus | **_Inprison upon joining._** |
| punishment_FF | **_Checks: sides; victim; collision; admin; CAS;_** |
| punishment_FF_checkNearHQ | **_Throw nades or place explosive._** |
| punishment_FF_addEH | **_Recommended entry point. Adds hooks._** |
| punishment_oceanGulag | **_Throws detainee on surfboard._** |
| punishment_release | **_Forgive & release._** |
| punishment_removeActionForgive | **_Anti-addAction._** |
| punishment_sentence_client | **_Timer box._** |
| punishment_sentence_server | **_Controls OceanGulag and Timer box._** |

***
_Author: Caleb Serafin, Håkon Rydland_ <br/>
_Date Updated: 07 November 2020_ <br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_