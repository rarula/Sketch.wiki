[日本語](https://github.com/rarula/Sketch/wiki) | English
<br><br/>

## API
### [register_item/normal](https://github.com/rarula/Sketch/wiki/register_item-%28normal%29-%5BEN%5D)

Register the item as normal

### [register_item/button](https://github.com/rarula/Sketch/wiki/register_item-%28button%29-%5BEN%5D)

Register an item as a button

### [register_item/variable](https://github.com/rarula/Sketch/wiki/register_item-%28variable%29-%5BEN%5D)

Register an item as temporary

### [unregister_item](https://github.com/rarula/Sketch/wiki/unregister_item-%5BEN%5D)

Unregister items that can be referenced from all locations

### [register_chest_minecart](https://github.com/rarula/Sketch/wiki/register_chest_minecart-%5BEN%5D)

Register the executor (Minecart with Chest)

### [build/chest_minecart](https://github.com/rarula/Sketch/wiki/build-%28chest_minecart%29-%5BEN%5D)

Create a menu in the executor's inventory

### [build/ender_chest](https://github.com/rarula/Sketch/wiki/build-%28ender_chest%29-%5BEN%5D)

Create a menu in the executor's ender chest

### [build/auto](https://github.com/rarula/Sketch/wiki/build-%28auto%29-%5BEN%5D)

Create a menu in the Minecart with Chest or Ender Chest opened by the executing player

### [set_menu](https://github.com/rarula/Sketch/wiki/set_menu-%5BEN%5D)

If the executor player has Minecart with Chest or Ender Chest open, it will be reconfigured in the specified menu

### [setup](https://github.com/rarula/Sketch/wiki/setup-%5BEN%5D)

Set up Sketch to work properly in the dimension of the execution point

## Event
### [#sketch:handler/on_close/chest_minecart](https://github.com/rarula/Sketch/wiki/on_close-%28chest_minecart%29-%5BEN%5D)

Called when a player closes a registered Minecart with Chest

### [#sketch:handler/on_close/ender_chest](https://github.com/rarula/Sketch/wiki/on_close-%28ender_chest%29-%5BEN%5D)

Called when a player closes the Ender Chest

### [#sketch:handler/on_open/chest_minecart](https://github.com/rarula/Sketch/wiki/on_open-%28chest_minecart%29-%5BEN%5D)

Called when a player opens a registered Minecart with Chest

### [#sketch:handler/on_open/ender_chest](https://github.com/rarula/Sketch/wiki/on_open-%28ender_chest%29-%5BEN%5D)

Called when a player opens the Ender Chest

### [#sketch:handler/on_select/chest_minecart](https://github.com/rarula/Sketch/wiki/on_select-%28chest_minecart%29-%5BEN%5D)

Called when a player selects a button in the Minecart with Chest menu

### [#sketch:handler/on_select/ender_chest](https://github.com/rarula/Sketch/wiki/on_select-%28ender_chest%29-%5BEN%5D)

Called when a player selects a button in the Ender Chest menu

### [#sketch:set_menu/chest_minecart](https://github.com/rarula/Sketch/wiki/set_menu-%28chest_minecart%29-%5BEN%5D)

Called when the menu is reconfigured to Minecart with Chest

### [#sketch:set_menu/ender_chest](https://github.com/rarula/Sketch/wiki/set_menu-%28ender_chest%29-%5BEN%5D)

Called when the menu is reconfigured to Ender Chest

### [#sketch:set_variable/chest_minecart](https://github.com/rarula/Sketch/wiki/set_variable-%28chest_minecart%29-%5BEN%5D)

Called when placing a temporary item in the Minecart with Chest

### [#sketch:set_variable/ender_chest](https://github.com/rarula/Sketch/wiki/set_variable-%28ender_chest%29-%5BEN%5D)

Called when placing a temporary item in the Ender Chest