The Templates are lists filled with vehicle classes, items and equipment for loadouts and a few markers etc.

This guide will try to explain you how to work with them and properly fill them.
## AI Templates
[AI Faction Example Template](https://github.com/official-antistasi-community/A3-Antistasi/blob/4c2ecf83c625d8050cd899b655c9f1fff9346ad2/A3-Antistasi/Templates/NewTemplates/%23Examples/FactionExample.sqf)

## Side Informations

**Name:** Name of the Faction, don't write the Full name.

**Spawnmarker:** Name given to the Factions Spawnmarker, simply just stick to FACTIONNAME Support corridor.

**Flag:** Classname, Can be found in CFGVehicles, in the editor usually something like "Flag_NATO_F".

**FlagTexture:** File path to a picture, can be found with commands like [Flagtexture](https://community.bistudio.com/wiki/flagTexture), at best stick to the Flagtexture that Flag used.

**FlagMarkerType:** Can be found in CFGMarkers and in the editor, used on factions airbases.

## Crates

**ammobox:** can be any kind of ammocrate, These are used at outposts, airbases, seaports and contain loot.
Inventory size doesen't matter on these, most have maximumLoad = 4000;

**SurrenderCrate:** can be any kind of ammocrate, These as spawn when units of that faction surrender and are used as buyable lootcrates.
Inventory size does matter on these, most have maximumLoad = 2000;.

**equipmentBox:** can be any kind of ammocrate, These are used in the salvage supplies mission.
Inventory size doesen't matter on these, most have maximumLoad = 7000;.


Keep in mind that if you use a different crate model you need to add nodes for it. [Logistics nodes](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Logistics-Setup)

##Vehicles

**vehiclesBasic:** The smallest vehicle a faction has, usually around 2 seats (driver + passenger), a quad for example.

**vehiclesLightUnarmed:** Unarmed light vehicle, usually around 4 to 5 seats, Cars, Mraps etc.

**vehiclesLightArmed:** Armed light vehicle, usually around 4 to 5 seats, Cars, Mraps etc.

**vehiclesTrucks:** Trucks, these should have a good amount of seats.

**vehiclesCargoTrucks:** Trucks, these only need to be able to load stuff, seats are optional.


**vehiclesCargoTrucks:** Trucks, these only need to be able to load stuff, seats are optional.

**vehiclesCargoTrucks:** Trucks, these only need to be able to load stuff, seats are optional.