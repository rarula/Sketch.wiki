[日本語](https://github.com/rarula/Sketch/wiki/build-(auto)) | English
<br><br/>

Create a menu in the Minecart with Chest or Ender Chest opened by the executing player

### Run
```mcfunction
function sketch:api/build/auto
```

### Arguments
| Storage | Type | Optional | Default value | Description |
| :- | :- | :- | :- | :- |
| sketch: in.id | any | false | - | Identifier of the menu to be created |
| sketch: in.contents | string[][] | false | - | Menu contents to be created |

### Example
```mcfunction
item replace block 10000 0 10000 container.0 with minecraft:apple
data modify storage sketch: in.key set value "a"
function sketch:api/register_item/button

data modify storage sketch: in.contents append value [a, a, a, a, a, a, a, a, a]
data modify storage sketch: in.contents append value [a, -, -, -, -, -, -, -, a]
data modify storage sketch: in.contents append value [a, a, a, a, a, a, a, a, a]

data modify storage sketch: in.id set value "main"
function sketch:api/build/auto
```
