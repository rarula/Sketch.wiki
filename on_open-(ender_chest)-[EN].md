[日本語](https://github.com/rarula/Sketch/wiki/on_open-(ender_chest)) | English
<br><br/>

Called when a player opens the Ender Chest.

### Execution context
| as | at |
| :- | :- |
| Player who opened Ender Chest | Player who opened Ender Chest |

### Example
```jsonc
// #> #sketch:handler/on_open/ender_chest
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
