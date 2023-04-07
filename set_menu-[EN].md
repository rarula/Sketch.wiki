[日本語](https://github.com/rarula/Sketch/wiki/set_menu) | English
<br><br/>

If the executor player has Minecart with Chest or Ender Chest open, it will be reconfigured in the specified menu

### Run
```mcfunction
function sketch:api/set_menu
```

### Arguments
| Storage | Type | Optional | Default value | Description |
| :- | :- | :- | :- | :- |
| sketch: in.id | any | false | - | Identifier of the menu to be reconfigured |

### Example
```mcfunction
data modify storage sketch: in.id set value "main"
execute as @a run function sketch:api/set_menu
```
