# Folder
**Punishment**

# Summary of Contents
* Adds EHs for Punishment FF check.
* Creates a hash table namespace for punishment data storage.
* Checks if a grenade or an explosive has been created near Petros.
* Confirms if the damage or shot reported is a FF event.
* Places the guilty player onto a surfboard randomly within 100m from the corner.
* Sends a one-time notification to any admin that someone has being found guilty of FF.
* Adds an action to the Admin's mobile device to forgive the player.


# Scope
Scans for FF between rebel players and Petros. (Petros is never guilty; Petros rightfully shot you.)

# Environment
Multiplayer with `tkPunish` enabled

# Functions
**class Punishment** <br/>
* punishment;
* punishment_addActionForgive;
* punishment_checkStatus
* punishment_dataGet
* punishment_dataRem
* punishment_dataSet
* punishment_dataNamespace
* punishment_FF
* punishment_FF_checkNearHQ
* punishment_FF_addEH
* punishment_notifyAdmin
* punishment_oceanGulag
* punishment_release
* punishment_removeActionForgive
* punishment_sentence_client
* punishment_sentence_server
<br/>

***
_Author: Caleb Serafin_ <br/>
_Date Updated: 05 June 2020_ <br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_