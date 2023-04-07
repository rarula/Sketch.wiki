日本語 | [English](https://github.com/rarula/Sketch/wiki/on_select-(chest_minecart)-%5BEN%5D)
<br><br/>

プレイヤーがチェスト付きトロッコのメニューでボタンを選択した時に呼び出されます

### 戻り値
| エンティティ | 説明 |
| :- | :- |
| @e[type=minecraft:chest_minecart, tag=Sketch.Target, limit=1] | プレイヤーに開かれているチェスト付きトロッコ |

| ストレージ | 型 | 説明 |
| :- | :- | :- |
| sketch: callback.id | any | 選択されたメニューの識別子 |
| sketch: callback.listener | any | 選択されたボタンのイベントリスナー |
| sketch: callback.selectedItem | Item | 選択されたボタンのNBT |
| sketch: callback.selectionType | "CLICK" \| "DROP" | 選択の種類 |
| sketch: callback.otherItems | Item[] | チェスト付きトロッコに入れられている通常のアイテムのリスト |

### 実行コンテキスト
| as | at |
| :- | :- |
| ボタンを選択したプレイヤー | ボタンを選択したプレイヤー |

### 例
```jsonc
// #> #sketch:handler/on_select/chest_minecart
{
    "values": [
        "menu_manager:handler/on_select"
    ]
}
```
```mcfunction
#> menu_manager:handler/on_select

say on_select
```
