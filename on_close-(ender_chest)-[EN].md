[日本語](https://github.com/rarula/Sketch/wiki/on_close-(ender_chest)) | English
<br><br/>

Called when a player closes the Ender Chest

### Return value
| Storage | Type | Description |
| :- | :- | :- |
| sketch: callback.otherItems | Item[] | List of normal items in Ender Chest |

### Execution context
| as | at |
| :- | :- |
| Player who closed Ender Chest | Player who closed Ender Chest |

### Example
```jsonc
// #> #sketch:handler/on_close/ender_chest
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
