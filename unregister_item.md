日本語 | [English](https://github.com/rarula/Sketch/wiki/unregister_item-%5BEN%5D)
<br><br/>

すべての場所から参照可能なアイテムの登録を解除します

### 呼び出し
```mcfunction
function sketch:api/unregister_item
```

### 引数
| ストレージ | 型 | オプション | デフォルト値 | 説明 |
| :- | :- | :- | :- | :- |
| sketch: in.key | string | false | - | 登録を解除するアイテムのキー |

### 例
```mcfunction
item replace block 10000 0 10000 container.0 with minecraft:apple
data modify storage sketch: in.key set value "a"
data modify storage sketch: in.isGlobal set value true
function sketch:api/register_item/button

data modify storage sketch: in.key set value "a"
function sketch:api/unregister_item
```
