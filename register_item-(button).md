日本語 | [English](https://github.com/rarula/Sketch/wiki/register_item-(button)-%5BEN%5D)
<br><br/>

アイテムをボタンとして登録します

### 呼び出し
```mcfunction
function sketch:api/register_item/button
```

### 引数
| 座標 | スロット | 説明 |
| :- | :- | :- |
| 10000 0 10000 | container.0 | 登録するアイテム |

| ストレージ | 型 | オプション | デフォルト値 | 説明 |
| :- | :- | :- | :- | :- |
| sketch: in.key | string | false | - | 登録するアイテムのキー |
| sketch: in.listener | any | true | - | 登録するアイテムのイベントリスナー |
| sketch: in.isGlobal | boolean | true | false | すべての場所から参照可能かどうか |

### 例
```mcfunction
item replace block 10000 0 10000 container.0 with minecraft:apple
data modify storage sketch: in.key set value "a"
function sketch:api/register_item/button

item replace block 10000 0 10000 container.0 with minecraft:cookie
data modify storage sketch: in.key set value "c"
data modify storage sketch: in.listener set value "cookieListener"
function sketch:api/register_item/button
```
