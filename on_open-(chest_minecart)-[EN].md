[日本語](https://github.com/rarula/Sketch/wiki/on_open-(chest_minecart)) | English
<br><br/>

Called when a player opens a registered Minecart with Chest.

### Return value
| Entity | Description |
| :- | :- |
| @e[type=minecraft:chest_minecart, tag=Sketch.Target, limit=1] | Minecart with Chest opened by player |

### Execution context
| as | at |
| :- | :- |
| Player who opened Minecart with Chest | Player who opened Minecart with Chest |

### Example
```jsonc
// #> #sketch:handler/on_open/chest_minecart
{
    "values": [
        "menu_manager:handler/on_open"
    ]
}
```
```mcfunction
#> menu_manager:handler/on_open

say on_open
```
