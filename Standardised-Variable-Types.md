Because SQF is a small dynamically typed scripting language, there is no default design in of structures and variable types. I have created this guideline to clear the confusion about how to express variable types for function. The following syntax design is inspired by C# Func<> delegates(Except that name/description is coming after the type).

# Simple Types
These names are based on the return of `typeName` engine command. Variable names/description go after the the <type>. UPPERCASE capitalisation is not strictly required.
```noLanguage 
<ARRAY> banList
<BOOL> easyMode
<CODE> crateFiller
<CONFIG> uniformParent
<CONTROL> vehicleBuyMenu
<DISPLAY> currentPlayerMenu
<GROUP> AIPatrol
<LOCATION> village1
<OBJECT> Petros
<SCALAR> chanceOfSuccess
<SCRIPT> waitForSleep
<SIDE> invaders
<STRING> plainMessage
<TEXT> fancyText
<NAMESPACE> storageLocation
<DIARY_RECORD> howToGetStartedGuide
<TASK> defendPetros

<NIL> Usually used when a function provides no meaningful return.
<ANY> Accepts any type, including nil.
<T> Generica Type
<T#> Generica Type if multiple are required, substitute # with an integer.
```

# Varaibles in Arrays
Arrays passed to functions are expected contain certain types. Just `<ARRAY>` will not provide enough information.
```noLanguage 
<ARRAY<STRING>> badList
<ARRAY<SCALAR>> weightedSelectionValues
```

# Anonymous Structs
Arrays can be used to pass around structured data. Such as a position, that has to maintain the same order and only 3 values. In this case `<ARRAY<SCALAR>>` will not do.
```noLanguage 
<SCALAR,SCALAR,SCALAR> A position or vector.
<ARRAY<SCALAR,SCALAR,SCALAR>> A list of positions or vectors

<STRING,ANY> A key-value pair.
<ARRAY<STRING,ANY>> A list of key-value pairs
```

# Named Structs
Some structs are common enough that almost everyone working with SQF will know what they are. This can provide a great simplification. PascalCase capitalisation is not strictly required.
```noLanguage 
<Pos3> A 3D position or vector
<Vec3> A 3D position or vector
<Poss> A 2D position or vector, such as marker positions.
<Vec2> A 2D position or vector, such as marker positions.

<ARRAY<Pos3>> A list of positions or vectors

<KeyPair> A key-value pair
<ARRAY<KeyPair>> A list of key-value pairs
```

### Common Named Structs
_Feel free to add common and strongly defined types here_<br/>
`<Pos#>` A collection of scalars where # represents the number of dimensions: `[4,2,0]`<br/>
`<Vec#>` A collection of scalars where # represents the number of dimensions: `[4,2,0]`<br/>
`<KeyPair>` A key-value pair. Key is string. Use in `getVariable`, and `hashMap get x`_(A3 v2.01)_: `["keyName",someValueOfAnyType]`<br/>
`<Map>` An unordered collection of key-value pairs. Key is string. Use in `createHashMapFromArray` _(A3 v2.01)_: `[["key1",value1],["key2",value2]]`<br/>
`<KeyPair<T>>` A key-value pair. Key is string. Use in `getVariable`, and `hashMap get x`_(A3 v2.01)_: `["keyName",someValueOfAnyType]`<br/>
`<Map<T>>` An unordered collection of key-value pairs. Key is always string. Values' type are specified: `[["key1",0.5],["key2",0.9]]`<br/>
`<UnitLoadout>` https://community.bistudio.com/wiki/Unit_Loadout_Array<br/>

# Code Params and Return 
Passing code around as delegates is required event handlers and actions. Specifying the parameters and return of code will be useful in it's required in SQF function. In order to shorten and simplify, `<>` may be omitted if it is not an unnamed struct. The following syntax is inspired by C# Func<> delegates as C++ delegates are a mess.
```sqf
_fnc_paired_selectRandom = {
    (_this apply {_x#0}) selectRandomWeighted (_this apply {_x#1});
}
```
If we wanted to accept a matching param and return signature, it could be expressed as:
```noLanguage 
<CODE<ARRAY<STRING,SCALAR>,STRING> A select random weighted function.
```

# Generic Functions
The above function does not care what type the values are, as they are just selected at random out an array. However, the return type is linked to the the input type. The params are first and return value last. The following is inspired by C# generics.
```sqf
_fnc_map_selectRandom = {
    selectRandom _this;  // Does not care what type the values are
}
```
If we wanted to accept a matching param and return signature, it could be expressed as:
```noLanguage 
<CODE<Map<T>,KeyPair<T>> A select random weighted function that takes any value type.
```
Sometimes multiple generic types may be required:
```sqf
_fnc_swap = {
    param ["_var1","_var2"];
    [_var2,_var1];
}
```
If we wanted to accept a matching param and return signature, it could be expressed as:
```noLanguage 
<CODE<T1,T2,<T2,T1>> A select random weighted function that takes any value type.
```