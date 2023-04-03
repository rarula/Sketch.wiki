実行地点のディメンションでデータパックを正常に動作させるための初期化を行います

### 呼び出し
```mcfunction
function sketch:api/setup
```

### 例
```mcfunction
#> menu:load

execute in minecraft:overworld run function sketch:api/setup
execute in minecraft:the_nether run function sketch:api/setup
execute in minecraft:the_end run function sketch:api/setup
```
