[日本語](https://github.com/rarula/Sketch/wiki/register_item-(normal)) | English
<br><br/>

Register the item as normal

### Run
```mcfunction
function sketch:api/register_item/normal
```

### Arguments
| Coordinates | Slot | Description |
| :- | :- | :- |
| 10000 0 10000 | container.0 | Item to be registered |

| Storage | Type | Optional | Default value | Description |
| :- | :- | :- | :- | :- |
| sketch: in.key | string | false | - | Key of the item to be registered |
| sketch: in.isGlobal | boolean | true | false | Whether it can be referenced from all locations |

### Example
```mcfunction
item replace block 10000 0 10000 container.0 with minecraft:apple
data modify storage sketch: in.key set value "a"
function sketch:api/register_item/normal
```
```mcfunction
#> menu:load

item replace block 10000 0 10000 container.0 with minecraft:cookie
data modify storage sketch: in.key set value "c"
data modify storage sketch: in.isGlobal set value true
function sketch:api/register_item/normal
```