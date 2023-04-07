日本語 | [English](https://github.com/rarula/Sketch/wiki/on_open-(ender_chest)-%5BEN%5D)
<br><br/>

プレイヤーがエンダーチェストを開いた時に呼び出されます

### 実行コンテキスト
| as | at |
| :- | :- |
| エンダーチェストを開いたプレイヤー | エンダーチェストを開いたプレイヤー |

### 例
```jsonc
// #> #sketch:handler/on_open/ender_chest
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