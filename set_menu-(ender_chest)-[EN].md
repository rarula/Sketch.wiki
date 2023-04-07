[日本語](https://github.com/rarula/Sketch/wiki/set_menu-(ender_chest)) | English
<br><br/>

Called when the menu is reconfigured to Ender Chest

### Return value
| Storage | Type | Description |
| :- | :- | :- |
| sketch: callback.id | any | Identifier of the menu to be reconfigured |

### Execution context
| as | at |
| :- | :- |
| Player with Ender Chest open | Player with Ender Chest open |

### Example
```jsonc
// #> #sketch:set_menu/ender_chest
{
    "values": [
        "menu_manager:set_menu"
    ]
}
```
```mcfunction
#> menu_manager:set_menu

execute if data storage sketch: callback{id:...} run ...
```
