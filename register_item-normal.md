アイテムを登録します

### 呼び出し
```mcfunction
function sketch:api/register_item/normal
```

### 引数
| 座標 | スロット | 説明 |
| :- | :- | :- |
| 10000 0 10000 | container.0 | 登録するアイテム |

| ストレージ | 型 | デフォルト | 説明 |
| :- | :- | :- | :- |
| sketch: in.key | string | - | 登録するアイテムのキー |
| sketch: in.isGlobal | boolean | false | すべての場所から参照可能かどうか |

### 例
```mcfunction
item replace block 10000 0 10000 container.0 with minecraft:apple
data modify storage sketch: in.key set value "a"
function sketch:api/register_item/normal

item replace block 10000 0 10000 container.0 with minecraft:cookie
data modify storage sketch: in.key set value "c"
function sketch:api/register_item/normal
```