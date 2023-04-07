[日本語](https://github.com/rarula/Sketch/wiki/on_close-(chest_minecart)) | English
<br><br/>

Called when a player closes a registered Minecart with Chest

### Return value
| Entity | Description |
| :- | :- |
| @e[type=minecraft:chest_minecart, tag=Sketch.Target, limit=1] | Minecart with Chest closed by player |

| Storage | Type | Description |
| :- | :- | :- |
| sketch: callback.otherItems | Item[] | List of normal items in Minecart with Chest |

### Execution context
| as | at |
| :- | :- |
| Player who closed Minecart with Chest | Player who closed Minecart with Chest |

### Example
```jsonc
// #> #sketch:handler/on_close/chest_minecart
{
    "values": [
        "menu_manager:handler/on_close"
    ]
}
```
```mcfunction
#> menu_manager:handler/on_close

say on_close
```
