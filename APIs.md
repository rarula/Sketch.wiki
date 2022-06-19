## [`sketch:api/create`](https://github.com/raruData/Sketch/blob/main/data/sketch/functions/api/create.mcfunction)
設定したアイテムからメニューを作成します

```mcfunction
function sketch:api/create
```

## [`sketch:api/fill`](https://github.com/raruData/Sketch/blob/main/data/sketch/functions/api/fill.mcfunction)
container.0 に配置されたアイテムをメニューに敷き詰めます
```mcfunction
function sketch:api/fill
```

## [`sketch:api/refresh`](https://github.com/raruData/Sketch/blob/main/data/sketch/functions/api/refresh.mcfunction)
メニューを初期化します

```mcfunction
function sketch:api/refresh
```

## [`sketch:api/register`](https://github.com/raruData/Sketch/blob/main/data/sketch/functions/api/register.mcfunction)
実行者のチェスト付きトロッコをSketchに登録します

```mcfunction
function sketch:api/register
```

## [`sketch:api/link`](https://github.com/raruData/Sketch/blob/main/data/sketch/functions/api/link.mcfunction)
実行者が最後にインタラクトした、Sketchに登録されているチェスト付きトロッコと紐付けます  
紐付けられたエンティティには `SketchTarget` タグが設定されます

```mcfunction
function sketch:api/link
```

## [`sketch:api/unlink`](https://github.com/raruData/Sketch/blob/main/data/sketch/functions/api/unlink.mcfunction)
実行者が最後にインタラクトした、Sketchに登録されているチェスト付きトロッコとの紐付けを解除します  

```mcfunction
function sketch:api/unlink
```