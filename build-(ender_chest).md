日本語 | [English](https://github.com/rarula/Sketch/wiki/build-(ender_chest)-%5BEN%5D)
<br><br/>

実行者のエンダーチェストにメニューを作成します

### 呼び出し
```mcfunction
function sketch:api/build/ender_chest
```

### 引数
| ストレージ | 型 | オプション | デフォルト値 | 説明 |
| :- | :- | :- | :- | :- |
| sketch: in.id | any | false | - | 作成するメニューの識別子 |
| sketch: in.contents | string[][] | false | - | 作成するメニューの内容 |

### 例
```mcfunction
item replace block 10000 0 10000 container.0 with minecraft:apple
data modify storage sketch: in.key set value "a"
function sketch:api/register_item/button

data modify storage sketch: in.contents append value [a, a, a, a, a, a, a, a, a]
data modify storage sketch: in.contents append value [a, -, -, -, -, -, -, -, a]
data modify storage sketch: in.contents append value [a, a, a, a, a, a, a, a, a]

data modify storage sketch: in.id set value "main"
execute as @a run function sketch:api/build/ender_chest
```
