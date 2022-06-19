## [`#sketch:on_open`](https://github.com/raruData/Sketch/blob/main/data/sketch/tags/functions/on_open.json)
プレイヤーが登録済みのチェスト付きトロッコを開いたときに呼び出されます

## [`#sketch:on_close`](https://github.com/raruData/Sketch/blob/main/data/sketch/tags/functions/on_close.json)
プレイヤーがメニューを閉じたときに呼び出されます
| 出力 | 型 | 説明 |
| :- | :- | :- |
| storage sketch: out.otherItems | Item[] | 閉じた後のメニューに含まれる外部のアイテムのリスト |

## [`#sketch:on_select`](https://github.com/raruData/Sketch/blob/main/data/sketch/tags/functions/on_select.json)
プレイヤーがボタンを選択したときに呼び出されます
| 出力 | 型 | 説明 |
| :- | :- | :- |
| storage sketch: out.id | any | 選択したボタンのid |
| storage sketch: out.selectedItem | Item | 選択したアイテムのNBT |
| storage sketch: out.otherItems | Item[] | 選択後のメニューに含まれる外部のアイテムのリスト |
| storage sketch: out.selectionType | "CLICK" \| "DROP" | 選択の種類（クリックかドロップ） |
