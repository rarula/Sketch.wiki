日本語 | [English](https://github.com/rarula/Sketch/wiki/set_menu-(ender_chest)-%5BEN%5D)
<br><br/>

エンダーチェストにメニューを再設定する時に呼び出されます

### 戻り値
| ストレージ | 型 | 説明 |
| :- | :- | :- |
| sketch: callback.id | any | 再設定するメニューの識別子 |

### 実行コンテキスト
| as | at |
| :- | :- |
| エンダーチェストを開いているプレイヤー | エンダーチェストを開いているプレイヤー |

### 例
```jsonc
// #> #sketch:set_menu/ender_chest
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
