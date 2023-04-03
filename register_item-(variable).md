メニュー作成時に置き換えられるアイテムを登録します

### 呼び出し
```mcfunction
function sketch:api/register_item/variable
```

### 引数
| ストレージ | 型 | オプション | デフォルト値 | 説明 |
| :- | :- | :- | :- | :- |
| sketch: in.key | string | false | - | 登録するアイテムのキー |
| sketch: in.isGlobal | boolean | true | false | すべての場所から参照可能かどうか |

### 例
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
