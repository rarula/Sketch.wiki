
## [`sketch:api/create`](data/sketch/functions/api/create.mcfunction)
配置されたアイテムからメニューを作成します
```mcfunction
# ボタンを配置する
item replace block 10000 -64 10000 container.11 with minecraft:barrier{Sketch:{id:"EXAMPLE_BUTTON"}, display:{Name:'"ボタン"'}}
item modify block 10000 -64 10000 container.11 sketch:button

# 配置したアイテムからメニューを作成
function sketch:api/create
```

## [`sketch:api/fill`](data/sketch/functions/api/fill.mcfunction)
container.0 に配置されたアイテムをメニューに敷き詰めます
```mcfunction
# 敷き詰めるアイテムを配置
item replace block 10000 -64 10000 container.0 with minecraft:gray_stained_glass_pane{Sketch:{id:"EXAMPLE_BACKGROUND"}, display:{Name:'"."'}}
item modify block 10000 -64 10000 container.0 sketch:button

# ボタンを敷き詰める
function sketch:api/fill
```

## [`sketch:api/refresh`](data/sketch/functions/api/refresh.mcfunction)
メニューを初期化します
```mcfunction
function sketch:api/refresh
```

## [`sketch:api/register`](data/sketch/functions/api/register.mcfunction)
実行者のチェスト付きトロッコをSketchに登録します
```mcfunction
summon minecraft:chest_minecart ~ ~ ~ {Tags:["ExampleEntity"]}
execute as @e[type=minecraft:chest_minecart, tag=ExampleEntity] run function sketch:api/register
```

## [`sketch:api/link`](data/sketch/functions/api/link.mcfunction)
最後にインタラクトした、Sketchに登録されているチェスト付きトロッコと紐付けます  
紐付けられたエンティティには `SketchTarget` タグが設定されます
```mcfunction
function sketch:api/link
...
```

## [`sketch:api/unlink`](data/sketch/functions/api/unlink.mcfunction)
最後にインタラクトした、Sketchに登録されているチェスト付きトロッコとの紐付けを解除します  
```mcfunction
...
function sketch:api/unlink
```