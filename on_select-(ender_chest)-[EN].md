[日本語](https://github.com/rarula/Sketch/wiki/on_select-(ender_chest)) | English
<br><br/>

Called when a player selects a button in the Ender Chest menu

### Return value
| Storage | Type | Description |
| :- | :- | :- |
| sketch: callback.id | any | Identifier of the selected menu |
| sketch: callback.listener | any | Event listener for selected button |
| sketch: callback.selectedItem | Item | NBT of the selected button |
| sketch: callback.selectionType | "CLICK" \| "DROP" | Type of Selection |
| sketch: callback.otherItems | Item[] | List of normal items in Ender Chest |

### Execution context
| as | at |
| :- | :- |
| Player who selected the button | Player who selected the button |

### Example
```jsonc
// #> #sketch:handler/on_select/ender_chest
{
    "values": [
        "menu_manager:handler/on_select"
    ]
}
```
```mcfunction
#> menu_manager:handler/on_select

say on_select
```
