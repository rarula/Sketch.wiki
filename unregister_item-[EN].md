[日本語](https://github.com/rarula/Sketch/wiki/unregister_item) | English
<br><br/>

Unregister items that can be referenced from all locations

### Run
```mcfunction
function sketch:api/unregister_item
```

### Arguments
| Storage | Type | Optional | Default value | Description |
| :- | :- | :- | :- | :- |
| sketch: in.key | string | false | - | Key of the item to be unregistered |

### Example
```mcfunction
item replace block 10000 0 10000 container.0 with minecraft:apple
data modify storage sketch: in.key set value "a"
data modify storage sketch: in.isGlobal set value true
function sketch:api/register_item/button

data modify storage sketch: in.key set value "a"
function sketch:api/unregister_item
```
