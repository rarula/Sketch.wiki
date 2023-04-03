実行者のプレイヤーが チェスト付きトロッコ・エンダーチェスト を開いている場合、 #sketch:set_menu を呼び出します

### 呼び出し
```mcfunction
function sketch:api/set_menu
```

### 引数
| ストレージ | 型 | オプション | デフォルト値 | 説明 |
| :- | :- | :- | :- | :- |
| sketch: in.id | any | false | - | 設定するメニューの識別子 |

### 例
```mcfunction
data modify storage sketch: in.id set value "main"
execute as @a run function sketch:api/set_menu
```
