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
* [punishment](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment) _Force punish, no questions._
* [punishment_addActionForgive](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-Add-Action-Forgive)
* [punishment_checkStatus](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-Check-Status)
* [punishment_dataGet](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-Data-Get)
* [punishment_dataRem](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-Data-Remove)
* [punishment_dataSet](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-Data-Set)
* [punishment_dataNamespace](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-Data-Namespace)
* [punishment_FF](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-FF)
* [punishment_FF_checkNearHQ](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-FF-Check-Near-HQ)
* [punishment_FF_addEH](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-FF-Add-Event-Handler) _Recommended entry point._
* [punishment_notifyAdmin](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-Notify-Admin)
* [punishment_oceanGulag](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-Ocean-Gulag)
* [punishment_release](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-Release) _Forgive & release._
* [punishment_removeActionForgive](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-Remove-Action-Forgive)
* [punishment_sentence_client](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-Sentence-Client)
* [punishment_sentence_server](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Punishment-Sentence-Server)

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