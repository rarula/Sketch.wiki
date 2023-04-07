日本語 | [English](https://github.com/rarula/Sketch/wiki/on_close-(ender_chest)-%5BEN%5D)
<br><br/>

プレイヤーがエンダーチェストを閉じた時に呼び出されます

### 戻り値
| ストレージ | 型 | 説明 |
| :- | :- | :- |
| sketch: callback.otherItems | Item[] | エンダーチェストに入っている通常のアイテムのリスト |

### 実行コンテキスト
| as | at |
| :- | :- |
| エンダーチェストを閉じたプレイヤー | エンダーチェストを閉じたプレイヤー |

### 例
```jsonc
// #> #sketch:handler/on_close/ender_chest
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
