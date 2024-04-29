Here you can find all permissions for **Chest Refill**

We recommend to avoid giving these permissions to the normal players as this plugin should be mainly used by admins.

**Actual for 2.0.2**

## 🔏 List of Permissions 🔏

| Command | Usage | Permission | Description |
| :------------- |------|-------------| -----|
| All commands | `/cr` | `chestrefill` | Gives access to **everything** |
| Help Command | `/cr help` | `chestrefill.command.help` | Gives access help command |
| List Command | `/cr list` | `chestrefill.command.list` | Shows the list of refillable containers. You can click on a chest to teleport to its location |
| Create Command | `/cr create <name>` | `chestrefill.command.create` | Toggles creation mode |
| Update Command | `/cr update` | `chestrefill.command.update` | Toggles update mode |
| Info Command | `/cr info` | `chestrefill.command.info` | Toggle info mode |
| Remove Command | `/cr remove [<container_name>]` | `chestrefill.remove` | Toggles removal mode |
| Set Open Message Command | `/cr setopenmessage [<message>]` | `chestrefill.command.setopenmesssage` | Sets container's open message. Don't provide message to remove it.
| Time Command | `/cr time <time>` | `chestrefill.command.time` | Toggles time mode. The provided time will be set on a clicked container. |
| SetName Command | `/cr setnamne <name>` | `chestrefill.command.setname` | Allows changing container's name |
| SearchAndCreate Command | `/cr searchandcreate [<restoreTime>] [<requiredPermission>]` | `chestrefill.command.scanandcreate` | Searches for containers in the selected zone (with wand) and converts them to refillable containers.
| Refill Command | `/cr refill <name>` | `chestrefill.command.refill` | Force refills a container |
| RefillAll Command | `/cr refillall` | `chestrefill.command.refillall` | Force refills all containers |
| Kits Commands | ======= | `chestrefill.command.kit.kits` | Lists available kits |
| Create Kit Command | `/cr createkit [name]` | `chestrefill.command.kit.create` | Toggles kit creation mode |
| Remove Kit Command | `/cr removekit [name]` | `chestrefill.command.kit.remove` | Removes a kit |
| Assign Kit Command | `/cr assignkit [name]` | `chestrefill.command.kit.assign` | Toggles assignment mode |
| Assign Loot Table Command | `/cr assign_loot_table <loot_table>` | `chestrefill.command.loottable.assign` | Toggles loot table assignment mode | 
| Wand Command | `/cr wand` | `chestrefill.command.wand` | Gives you Chest Refill Wand |
| Deselect Command | `/cr desel` | `chestrefill.command.deselect` | Clears wand selection points |
| SetPlaceInRandomSlots Command | `/cr set_place_items_in_random_slots <value>` | `chestrefill.command.setplaceitemsinrandomslots` | Makes container refill items in random slots |
| SetHiddenIfNoItems Command | `/cr set_hidden_if_no_items <value>` | `chestrefill.command.sethiddenifnoitems` | Makes container hidden when it is empty |
| SetHidingBlock Command | `/cr set_hiding_block <hiding_block>` | `chestrefill.command.sethidingblock` | Sets block that will be used when container is hidden when it has 0 items |
| SetIndestructible Command | `cr set_indestructible <true\|false>` | `chestrefill.command.setindestructible` | Makes container indestructible
| Version Notify | Not a command | `chestrefill.version.notify` | Notifies a joining player about the new version of the plugin |