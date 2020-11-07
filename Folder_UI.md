# UI

Full path : A3-Antistasi/functions/Folder_UI <br/>
Parent : [functions](https://github.com/official-antistasi-community/A3-Antistasi/wiki/Folder_functions)

***

## Functions
| Name | Description |
|-|-|
| customHint | Adds an item to notification stack. |
| customHintDismiss | Dequeues the top hint. |
| customHintInit | Adds EH to detect presses to hide hints. Defines variables. |
| customHintRender | Renders top item on customHint queue. |
| shader_ratioToHex | Converts a base-10 ratio to a two digit hex intensity. |

## Folders
| Name | Description |
|-|-|
| images | Contains assets used in notifications |

***

## customHint
* Provides rich hint formatting.
* Allows users to dismiss hints with `User Action 12` or after auto-timeout.
* Hints are displayed in a LIFO order (Last in First Out).

## shader_
* Provides calculations for colours and shading.

***
_Author: Caleb Serafin_ <br/>
_Date Updated: 07 November 2020_ <br/>
_License: MIT License, Copyright (c) 2019 Barbolani & The Official AntiStasi Community_