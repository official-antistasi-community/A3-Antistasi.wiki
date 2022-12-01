# Please note that this systems are to be updated in near future, as we currently are converting Antistasi from a Mission into a Mod

# Map Porting

## Map selection
Not every map is fit for the use with Antistasi.
Antistasi has some requirements that should be met in order to have a map that is properly playable and working with the systems that are within the mission.
Some of the requirements are:
- a more or less connected road system
- a decent size from at least 10x10km
- villages and cities placed on the map with the correct CfgWorld-Name-Types
- in the optimal case at least one airfield
- the map should be free of clutter aka post-apocalyptic maps are not the best, especially when it comes to pathfinding

We have already looked at a ton of maps anc collected the feedback. Here you can find the [Antistasi Map Consideration List](https://docs.google.com/spreadsheets/d/18SQCwXzGA8WoxCz8YBgBHZgEu1-uXQmqTMqCxQpADRQ/edit#gid=0) 

## Necessary steps to port a map
### Setting up the NavGrid
All maps need a custom navigation grid used for spawning vehicles and directing convoys.<br/>
Quick start guide and generation can be found on [Street Artist Generation](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Street-Artist-Generation).<br/>
See [Street Artist Editor](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Street-Artist-Editor) for A3-Antistasi navGrid Guidelines (and GIFs!).<br/>

### Setting up the mission.sqm
Of course not only the navGrid has to be prepared, but also the mission in itself.<br/>
Antistasi utilizes a system of different markers to recognize, where units and assets should be spawned, detected and/or deleted. These markers need to follow certain rules to be able to be recognized properly.<br/>

Example:<br/>
In the picture below you see the markers that can be used for an airport.<br/>
The main marker is the one called `airport_1`. This marker should cover the whole area of the airport and units will only spawn and man buildings/statics within the marker. Patrols will spawn outside of the marker.<br/>
As visible, all other markers (besides the spawnPoint, which is the starting point for convoys) have the first 4 letters of `airport`, then the matching number and then the purpose identifier following. This way the code knows the purpose as well as the belonging of said marker to the main marker.<br/>
![image](https://user-images.githubusercontent.com/50651578/153587394-ae00c865-bd08-42e0-96e7-7e59a212d1bb.png)
The same concept is used for seaports `seap`, outposts `outp`, factories `fact` and resources `reso`.

[marker explanation missing]

### Setting up the folder structure and other necessary files
[content missing]

# Mod Porting / Mod Compatibility

## Setting up the Mod Detection
Information regarding setting up the Mod Detection can be found behind [this link](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Mod-Detection)

## Setting up the Templates
Information regarding setting up the Mod Detection can be found behind [this missing link]

## Setting up the Logistic System
Information regarding setting up the Logistic System can be found behind [this link](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Logistics-Setup)