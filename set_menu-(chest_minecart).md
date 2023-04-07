日本語 | [English](https://github.com/rarula/Sketch/wiki/set_menu-(chest_minecart)-%5BEN%5D)
<br><br/>

チェスト付きトロッコにメニューを再設定する時に呼び出されます

### 戻り値
| エンティティ | 説明 |
| :- | :- |
| @e[type=minecraft:chest_minecart, tag=Sketch.Target, limit=1] | プレイヤーに開かれているチェスト付きトロッコ |

| ストレージ | 型 | 説明 |
| :- | :- | :- |
| sketch: callback.id | any | 再設定するメニューの識別子 |

### 実行コンテキスト
| as | at |
| :- | :- |
| チェスト付きトロッコを開いているプレイヤー | チェスト付きトロッコを開いているプレイヤー |

### 例
```jsonc
// #> #sketch:set_menu/chest_minecart
{
    "values": [
        "menu_manager:set_menu"
    ]
}
```
```mcfunction
#> menu_manager:set_menu

execute if data storage sketch: callback{id:...} run ...
```
