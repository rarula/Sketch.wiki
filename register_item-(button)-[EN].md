[日本語](https://github.com/rarula/Sketch/wiki/register_item-(button)) | English
<br><br/>

Register an item as a button

### Run
```mcfunction
function sketch:api/register_item/button
```

### Arguments
| Coordinates | Slot | Description |
| :- | :- | :- |
| 10000 0 10000 | container.0 | Item to be registered |

| Storage | Type | Optional | Default value | Description |
| :- | :- | :- | :- | :- |
| sketch: in.key | string | false | - | Key of the item to be registered |
| sketch: in.listener | any | true | - | Event listener for the item to be registered |
| sketch: in.isGlobal | boolean | true | false | Whether it can be referenced from all locations |

### Example
```mcfunction
item replace block 10000 0 10000 container.0 with minecraft:apple
data modify storage sketch: in.key set value "a"
function sketch:api/register_item/button

item replace block 10000 0 10000 container.0 with minecraft:cookie
data modify storage sketch: in.key set value "c"
data modify storage sketch: in.listener set value "cookieListener"
function sketch:api/register_item/button
```
