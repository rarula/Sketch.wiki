[日本語](https://github.com/rarula/Sketch/wiki/set_menu-(chest_minecart)) | English
<br><br/>

Called when the menu is reconfigured to Minecart with Chest

### Return value
| Entity | Description |
| :- | :- |
| @e[type=minecraft:chest_minecart, tag=Sketch.Target, limit=1] | Minecart with Chest opened by player |

| Storage | Type | Description |
| :- | :- | :- |
| sketch: callback.id | any | Identifier of the menu to be reconfigured |

### Execution context
| as | at |
| :- | :- |
| Player with Minecart with Chest open | Player with Minecart with Chest open |

### Example
```jsonc
// #> #sketch:set_menu/chest_minecart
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
