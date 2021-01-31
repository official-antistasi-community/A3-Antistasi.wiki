Title says it all
--------------------------------------------------------
--City Data Extraction--
A script that will return the Name, Civilian Count, type, position, and Size (x,y) in that order.

Usage: Copy & paste into A3 Debug console, run as local exec.

```sqf
_outputData = [];
"(getText (_x >> ""type"") in [""NameCityCapital"", ""NameCity"", ""NameVillage"", ""CityCenter""]) &&
!(getText (_x >> ""Name"") isEqualTo """") &&
!((configName _x) in [""Lakatoro01"", ""Galili01"",""Sosovu01"", ""Ipota01"", ""Malden_C_Airport"", ""FobNauzad"", ""FobObeh"", ""22"", ""23"", ""toipela"", ""hirvela"", ""Kuusela"", ""Niemela""])"
configClasses (configfile >> "CfgWorlds" >> worldName >> "Names") apply {

	_nameX = configName _x;
	_sizeX = getNumber (_x >> "radiusA");
	_sizeY = getNumber (_x >> "radiusB");
	_size = [_sizeY, _sizeX] select (_sizeX > _sizeY);
	_pos = getArray (_x >> "position");
	_size = [_size, 400] select (_size < 400);	
	_type = getText (_x >> "type");

	_numCiv = if (!isNull server) then {server getVariable _namex};
	if (isNil "_numCiv" || {!(_numCiv isEqualType 0)}) then
	{
		_numCiv = (count (nearestObjects [_pos, ["house"], _size]));
	};

	_outputData pushBack [_namex, _numCiv, _type, _pos, _sizeX, _sizeY];
};
_outputData 
```
Credits: Preen and Hakon
--------------------------------------------------------