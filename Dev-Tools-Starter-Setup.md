Setting up dev tools and extensions or add-ons can be a pain. Here is a summery of links and copy-paste solutions.

# Arma 3 Dev Extensions
| Name | Steam URL |
| - | - |
| 3den Enhanced | http://steamcommunity.com/sharedfiles/filedetails/?id=623475643 |
| CBA_A3 | http://steamcommunity.com/sharedfiles/filedetails/?id=450814997 |
| Debug Console | http://steamcommunity.com/sharedfiles/filedetails/?id=1231625987 |
| Enhanced Movement | http://steamcommunity.com/sharedfiles/filedetails/?id=333310405 |
| Extended Function Viewer | http://steamcommunity.com/sharedfiles/filedetails/?id=1678581937 |
| User Input Menus | http://steamcommunity.com/sharedfiles/filedetails/?id=1673595418 |
| Zeus Enhanced | http://steamcommunity.com/sharedfiles/filedetails/?id=1779063631 |

Do not use the following to join servers with Battleye enabled!
| Name | Steam URL |
| - | - |
| Intercept Minimal Dev | http://steamcommunity.com/sharedfiles/filedetails/?id=1645973522 |
| ArmaZeusCache | http://steamcommunity.com/sharedfiles/filedetails/?id=1908099028 |
| Arma Debug Engine | (currently being fixed, do not load) https://steamcommunity.com/sharedfiles/filedetails/?id=1585582292 |
| Arma Script Profiler | (currently being fixed, do not load) https://steamcommunity.com/sharedfiles/filedetails/?id=1652506957 |

# Code Editor Extensions

## Visual Studio Code
| Name & Link | Description |
| - | - |
| [SQF Language](https://marketplace.visualstudio.com/items?itemName=Armitxes.sqf) | Provides language for SQF extensions and highlighting. |
| [SQF Wiki](https://marketplace.visualstudio.com/items?itemName=EelisLynne.sqf-wiki) | Hover over command, see explanation. |
| [SQFLint](https://marketplace.visualstudio.com/items?itemName=skacekachna.sqflint) | Under lines some errors, quite a few false positives, so take it with a pinch of salt. Do not wait for it to finish Indexing as it will struggle since there is no description.ext in src folder. |
| [Arma 3 - Open Last RPT](https://marketplace.visualstudio.com/items?itemName=bux578.vscode-openlastrpt) | Ctrl+Shift+P -> `Open Last` -> [enter]: will open the last RPT. |
| [Save and Run](https://marketplace.visualstudio.com/items?itemName=wk-j.save-and-run) | Requires some config, see bellow. |

### Save and Run
Allows running a specified script or program when a keybind is pressed, or a specific filetype is saved.
The extension does provide documentation, but here is an example that I use with this repository. (Edit the WORKSPACE settings. It's already in .gitIgnore)
_`...\A3-Antistasi\.vscode\settings.json`_
```json
{
  "saveAndRun": {
    "commands": [
      {
      "match": ".sqf",
      "cmd": "Tools\\\"Antistasi Dev Deploy.exe\"",
      "useShortcut": false,
      "silent": true
      },
      {
      "match": ".sqm",
      "cmd": "Tools\\\"Antistasi Dev Deploy.exe\"",
      "useShortcut": false,
      "silent": true
      },
      {
      "match": ".ext",
      "cmd": "Tools\\\"Antistasi Dev Deploy.exe\"",
      "useShortcut": false,
      "silent": true
      },
      {
      "match": ".hpp",
      "cmd": "Tools\\\"Antistasi Dev Deploy.exe\"",
      "useShortcut": false,
      "silent": true
      }
    ]
  }
}
```

## Atom
| Name & Link | Description |
| - | - |
| \[name\]\(link to addon\) | Dev's short description |

If you have any questions please get in contact with a member of the Dev-Team