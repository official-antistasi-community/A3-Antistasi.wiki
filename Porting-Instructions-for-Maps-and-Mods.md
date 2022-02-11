# Map Navigation Grid
All maps need a custom navigation grid used for spawning vehicles and directing convoys.<br/>
Quick start guide and generation can be found on [Street Artist Generation](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Street-Artist-Generation).<br/>
See [Steet Artist Editor](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Street-Artist-Editor) for A3-Antistasi navGrid Guidelines (and GIFs!).<br/>

# Mod Compatibility Setup
All mods that are used for the mission or that you may want to add in the future have to be set up to be compatible with the mission.
The following guides should point you in the right direction: [Mod Compatibility Setup](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Mod-Compatibility-Setup)
# Other Porting Instructions
**There are currently no other porting instructions available. Please ask us on discord for clear instructions**

# Maps being considered
[Maps](https://docs.google.com/spreadsheets/d/18SQCwXzGA8WoxCz8YBgBHZgEu1-uXQmqTMqCxQpADRQ/edit#gid=0)

# Hints and tricks
To check that you have all the assets, make a composition of the assets from a completed map, then load it in the new map.

# Steps
1. Generate Navigation Grid.
2. Create a new folder in A3-Antistasi/Map-Templates in the format Antistast-map_name.map_name_extension. Ex) Antistasi-Sahrani.sara please note that the ending extension is .sara which is lowercases, sometimes they will be uppercased. It is in the best interest that the developer check the extension by create a simple MP misson of the map.
3. create two subdirectors in the newly created folder, named Navigation and Pictures. Ex) Antistasi-Sahrani.sara/Navigation and  Antistasi-Sahrani.sara/Pictures
4. Create a blank mp mission in the editor and save it. It can be named anything.
5. Copy the created mission.sqm into the map-template folder that was created. Not the created subdirectors.
6. Copy the Navigation Grid file from step one into the navigation folder.
7. keep pictures blank for now or copy them from on of the other folders in map-templates.
8. copy a description file from another folder into the map-template folder that was created.

sanity check point. You should have created three folders. Using Sahrani as an example. A3-Antistasi/Map-Templates/Antistasi-Sahrani.sara, A3-Antistasi/Map-Templates/Antistasi-Sahrani.sara/Navigation, A3-Antistasi/Map-Templates/Antistasi-Sahrani.sara/Pictures. In A3-Antistasi/Map-Templates/Antistasi-Sahrani.sara you should have a description.ext file and a mission.sqm file. In A3-Antistasi/Map-Templates/Antistasi-Sahrani.sara/Navigation you should have a navigation grid file. Pictures can be empty or copied over for right now.

9. Run dev deploy and verify that a folder in the format Antistasi-map_name-TAG.map_name_extension exists and is filled with files need for Antistasi in your mpmission folder under your profile.
10. Run the mp mission in the editor in lan to verify that mission was copied correctly.
11. TBC