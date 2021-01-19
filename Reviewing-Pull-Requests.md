The style of reviewing code is very different per person.<br/>
However, here is an example for getting started:<br/>

# Overview
I take 7 skims (quickly reading and not paying much attention) over the code looking for these things:
```
* [ ] Indentation & Headers
* [ ] Naming Conventions & Grammar
* [ ] Macros
* [ ] Param & Call
* [ ] Global Variables
* [ ] Local Variables
* [ ] Logic (Will take the longest)
```

### Equipment
* I have lined paper or an Excel spreadsheet to take notes.
* Coffee or Tea is a good review parter.

## Indentation & Headers
* This only applies to new or rewritten functions.
* Indentation must be in spaces. 4 spaces is normal. However, if there are a lot of indentation (Barbolani's `if-else` chaines), then less spaces are acceptable. I use Visual Studio Code to Check-Out the Pull-Request, then I search for the tab character so it will be highlighted.
* Headers must attempt the standard header https://github.com/official-antistasi-community/A3-Antistasi/wiki/Standardised-Header. 
<br/> 

 **Not all of the header information is necessary. The most important lines are:** <br/>
• `Author` (original author and people who might of helped him/her)<br/>
• `Arguments`&`Return Value` (Does not need to be as specific as `Standardised-Variable-Types`. For example just `<ARRAY>` would be fine. All arguments in `param` must be listed here.)<br/>
• `Environment` (This is important, if it uses `sleep` it cannot be run from the debug console)<br/>

## Naming Conventions & Grammar
* People should not name their variables `_a`,`_69`, `_someUnrelatedName`, `_bbv`, `_bbc`. The variable name should describe what it holds. 
* Grammar is not important, and only matters when text is displayed to the player, using `A3A_fnc_customHint`, `systemChat` ect.

## Macros
* Macros are not common. When they are used, just check that they are correct and will not cause problems.

## Param & Call
* Double check that the arguments for `call` match the `param` in the function. Check that the function always returns the expected type.

## Global Variables
* All global variables created must be prefixed. `banList` will not be accepted, it must be `A3A_banList`. 
* Check that global variables are always created before they are used.
* Tell the author if there are possible race-conditions. Usually when clients modify arrays and then broadcast with `publicVariable` or `setVariable [name,value,true]`

## Local Variables
* All must be declare with `private`.
* Check that a local variable is not used in a `spawn` as it will not be defined in that scope.

## Logic
* No syntax errors.
* No undefined edge-cases.
* Does not need to be 100% optimised. But it cannot be slow when there is a better way to code a function. (Check nested `findIf`, `forEach`, `forFrom`,multiple `nearObject` ect.)
* Make sure everthing works as expected.