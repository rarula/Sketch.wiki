日本語 | [English](https://github.com/rarula/Sketch/wiki/on_open-(chest_minecart)-%5BEN%5D)
<br><br/>

プレイヤーが登録済みのチェスト付きトロッコを開いた時に呼び出されます

### 戻り値
| エンティティ | 説明 |
| :- | :- |
| @e[type=minecraft:chest_minecart, tag=Sketch.Target, limit=1] | プレイヤーに開かれたチェスト付きトロッコ |

### 実行コンテキスト
| as | at |
| :- | :- |
| チェスト付きトロッコを開いたプレイヤー | チェスト付きトロッコを開いたプレイヤー |

### 例
```jsonc
// #> #sketch:handler/on_open/chest_minecart
{
    "values": [
        "menu_manager:handler/on_open"
    ]
}
```
```mcfunction
#> menu_manager:handler/on_open

say on_open
```
