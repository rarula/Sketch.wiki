日本語 | [English](https://github.com/rarula/Sketch/wiki/on_close-(chest_minecart)-%5BEN%5D)
<br><br/>

プレイヤーが登録済みのチェスト付きトロッコを閉じた時に呼び出されます

### 戻り値
| エンティティ | 説明 |
| :- | :- |
| @e[type=minecraft:chest_minecart, tag=Sketch.Target, limit=1] | プレイヤーに閉じられたチェスト付きトロッコ |

| ストレージ | 型 | 説明 |
| :- | :- | :- |
| sketch: callback.otherItems | Item[] | チェスト付きトロッコに入っている通常のアイテムのリスト |

### 実行コンテキスト
| as | at |
| :- | :- |
| チェスト付きトロッコを閉じたプレイヤー | チェスト付きトロッコを閉じたプレイヤー |

### 例
```jsonc
// #> #sketch:handler/on_close/chest_minecart
{
    "values": [
        "menu_manager:handler/on_close"
    ]
}
```
```mcfunction
#> menu_manager:handler/on_close

say on_close
```
