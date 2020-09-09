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
* punishment &ensp;&ensp;**_Force punish, no questions._**
* punishment_addActionForgive &ensp;&ensp;**_Detainee and Admin._**
* punishment_checkStatus &ensp;&ensp;**_Inprison upon joining._**
* punishment_dataGet &ensp;&ensp;**_Map KeyPair._**
* punishment_dataRem &ensp;&ensp;**_Map KeyPair._**
* punishment_dataSet &ensp;&ensp;**_Map KeyPair._**
* punishment_dataNamespace &ensp;&ensp;**_Map KeyPair._**
* punishment_FF &ensp;&ensp;**_Checks: sides; victim; collision; admin; CAS;_**
* punishment_FF_checkNearHQ &ensp;&ensp;**_Throw nades or place explosive._**
* punishment_FF_addEH &ensp;&ensp;**_Recommended entry point. Adds hooks._**
* punishment_notifyAdmin &ensp;&ensp;**_Hint box._**
* punishment_notPlayer &ensp;&ensp;**_Checks if passed variable is an object and a player._**
* punishment_oceanGulag &ensp;&ensp;**_Throws detainee on surfboard._**
* punishment_release &ensp;&ensp;**_Forgive & release._**
* punishment_removeActionForgive &ensp;&ensp;**_Anti-addAction._**
* punishment_sentence_client &ensp;&ensp;**_Timer box._**
* punishment_sentence_server &ensp;&ensp;**_Controls OceanGulag and Timer box._**

# Scope & Environment
Scans for FF between rebel players and Petros. (Petros is never guilty; Petros rightfully shot you.)<br/>
Multiplayer with `tkPunish` enabled.<br/>

***
_Author: Caleb Serafin_ <br/>
_Date Updated: 09 September 2020_ <br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_