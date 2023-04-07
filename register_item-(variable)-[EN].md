[日本語](https://github.com/rarula/Sketch/wiki/register_item-(variable)) | English
<br><br/>

Register an item as temporary

### Run
```mcfunction
function sketch:api/register_item/variable
```

### Arguments
| Storage | Type | Optional | Default value | Example |
| :- | :- | :- | :- | :- |
| sketch: in.key | string | false | - | Key of the item to be registered |
| sketch: in.isGlobal | boolean | true | false | Whether it can be referenced from all locations |

### Example
```mcfunction
data modify storage sketch: in.key set value "a"
function sketch:api/register_item/variable
```
```mcfunction
#> menu:load

data modify storage sketch: in.key set value "c"
data modify storage sketch: in.isGlobal set value true
function sketch:api/register_item/variable
```
