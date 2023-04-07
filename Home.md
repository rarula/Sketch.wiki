日本語 | [English](https://github.com/rarula/Sketch/wiki/Home-%5BEN%5D)
<br><br/>

## API
### [register_item/normal](https://github.com/rarula/Sketch/wiki/register_item-%28normal%29)

アイテムを通常のまま登録します

### [register_item/button](https://github.com/rarula/Sketch/wiki/register_item-%28button%29)

アイテムをボタンとして登録します

### [register_item/variable](https://github.com/rarula/Sketch/wiki/register_item-%28variable%29)

アイテムを仮のものとして登録します

### [unregister_item](https://github.com/rarula/Sketch/wiki/unregister_item)

すべての場所から参照可能なアイテムの登録を解除します

### [register_chest_minecart](https://github.com/rarula/Sketch/wiki/register_chest_minecart)

実行者のチェスト付きトロッコを登録します

### [build/chest_minecart](https://github.com/rarula/Sketch/wiki/build-%28chest_minecart%29)

実行者のチェスト付きトロッコにメニューを作成します

### [build/ender_chest](https://github.com/rarula/Sketch/wiki/build-%28ender_chest%29)

実行者のエンダーチェストにメニューを作成します

### [build/auto](https://github.com/rarula/Sketch/wiki/build-%28auto%29)

実行者のプレイヤーが開いている チェスト付きトロッコ または エンダーチェスト にメニューを作成します

### [set_menu](https://github.com/rarula/Sketch/wiki/set_menu)

実行者のプレイヤーが チェスト付きトロッコ または エンダーチェスト を開いている場合、指定されたメニューで再設定します

### [setup](https://github.com/rarula/Sketch/wiki/setup)

実行地点のディメンションで Sketch を正常に動作させるためのセットアップを行います

## イベント
### [#sketch:handler/on_close/chest_minecart](https://github.com/rarula/Sketch/wiki/on_close-%28chest_minecart%29)

プレイヤーが登録済みのチェスト付きトロッコを閉じた時に呼び出されます

### [#sketch:handler/on_close/ender_chest](https://github.com/rarula/Sketch/wiki/on_close-%28ender_chest%29)

プレイヤーがエンダーチェストを閉じた時に呼び出されます

### [#sketch:handler/on_open/chest_minecart](https://github.com/rarula/Sketch/wiki/on_open-%28chest_minecart%29)

プレイヤーが登録済みのチェスト付きトロッコを開いた時に呼び出されます

### [#sketch:handler/on_open/ender_chest](https://github.com/rarula/Sketch/wiki/on_open-%28ender_chest%29)

プレイヤーがエンダーチェストを開いた時に呼び出されます

### [#sketch:handler/on_select/chest_minecart](https://github.com/rarula/Sketch/wiki/on_select-%28chest_minecart%29)

プレイヤーがチェスト付きトロッコのメニューでボタンを選択した時に呼び出されます

### [#sketch:handler/on_select/ender_chest](https://github.com/rarula/Sketch/wiki/on_select-%28ender_chest%29)

プレイヤーがエンダーチェストのメニューでボタンを選択した時に呼び出されます

### [#sketch:set_menu/chest_minecart](https://github.com/rarula/Sketch/wiki/set_menu-%28chest_minecart%29)

チェスト付きトロッコにメニューを再設定する時に呼び出されます

### [#sketch:set_menu/ender_chest](https://github.com/rarula/Sketch/wiki/set_menu-%28ender_chest%29)

エンダーチェストにメニューを再設定する時に呼び出されます

### [#sketch:set_variable/chest_minecart](https://github.com/rarula/Sketch/wiki/set_variable-%28chest_minecart%29)

チェスト付きトロッコに仮のアイテムを配置する時に呼び出されます

### [#sketch:set_variable/ender_chest](https://github.com/rarula/Sketch/wiki/set_variable-%28ender_chest%29)

エンダーチェストに仮のアイテムを配置する時に呼び出されます