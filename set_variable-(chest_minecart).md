日本語 | [English](https://github.com/rarula/Sketch/wiki/set_variable-(chest_minecart)-%5BEN%5D)
<br><br/>

チェスト付きトロッコに仮のアイテムを配置する時に呼び出されます

配置するアイテムには、次のうちから一つのitem_modifierを適用する必要があります
- sketch:register_item/normal (通常のアイテムとして指定)
- sketch:register_item/button (ボタンとして指定)

### 引数
| 座標 | スロット | 説明 |
| :- | :- | :- |
| 10000 0 10000 | container.0 | 配置するアイテム |

| ストレージ | 型 | オプション | デフォルト値 | 説明 |
| :- | :- | :- | :- | :- |
| sketch: in.listener | any | true | - | 配置するアイテムのイベントリスナー |

### 戻り値
| エンティティ | 説明 |
| :- | :- |
| @a[tag=Sketch.Player] | チェスト付きトロッコを開いているプレイヤー |

| ストレージ | 型 | 説明 |
| :- | :- | :- |
| sketch: callback.id | any | 配置するメニューの識別子 |
| sketch: callback.key | string | 配置するアイテムのキー |
| sketch: callback.slot | byte | 配置するアイテムのスロット |

### 実行コンテキスト
| as | at |
| :- | :- |
| 仮のアイテムが配置されるチェスト付きトロッコ | 仮のアイテムが配置されるチェスト付きトロッコ |

### 例
```jsonc
// #> #sketch:set_variable/chest_minecart
{
    "values": [
        "menu_manager:set_variable"
    ]
}
```
```mcfunction
#> menu_manager:set_variable

item replace block 10000 0 10000 container.0 with minecraft:apple
item modify block 10000 0 10000 container.0 sketch:register_item/button
data modify storage sketch: in.listener set value "giveApple"
```
