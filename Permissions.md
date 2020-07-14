## Table of Contents
1.  [All Permissions](#Full-List)
2.  [Permission Groups](#Groups)
## Full List
### Arguments with [] are optional although require higher permission.
**For example:**
```
/clear - Requires essentialserver.clear
/clear [player] - Requires essentialserver.clear.others
```
If a player has 'somePerm.others', they will also have 'somePerm'

**For example:**
```
A player with essentialserver.clear.others can run /clear and /clear <player>
Although a player with essentialserver.clear can run /clear, but not /clear <player>
```
|Command|Permission|Description|
|-|-|-|
|`/es`|`essntialserver.info`|Shows basic plugin information|
|`/es reload`|`essntialserver.reload`|Reloads the warps and configuration.|
|`/eshelp`|` essentialserver.help`|Shows the basic help for commands in this plugin.|
|`/clear [player]`|`essentialserver.clear`|Clears your inventory or the player specified.|
|`/feed [player]`|`essentialserver.feed`|Fill your tummy with some invisible food.|
|`/heal [player]`|`essentialserver.heal`|Heal yourself or the player specified.|
|`/god [player]`|`essentialserver.god`|Makes you or the player completely invincible.|
|`/kill [player]`|`essentialserver.kill`|Kill yourself or the player specified.|
|`/fly [player]`|`essentialserver.fly`|Makes you or the player take flight.|
|`/tp <player1> [player2]`|`essentialserver.tp`|Teleports you to the specified player or teleports player1 to player2|
||`essentialserver.tp.bypass-cooldown`|Bypass the teleportation cooldown.|
|`/burn [player]`|`essentialserver.burn`|Burns you or the specified player.|
|`/smite [player]`|`essentialserver.smite`|May the power of thor be bestowed upon you.|
|`/spawn [player]`|`essentialserver.spawn`|Teleports you or the player to spawn.|
|`/vanish [player]`|`essentialserver.vanish`|Become invisible to everyone on the server!|
|`/setspawn`|`essentialserver.setspawn`|Set the spawn for the server.|
|`/gamemode <mode> [player]`|`essentialserver.gamemode`|Changes your gamemode or the player.|
|`/invsee [player]`|`essentialserver.invsee`|Allows you to look inside of players inventory.|
|`/warp`|`essentialserver.warp`|Teleport to the specified warp or view your accessible warps.|
|`/warp <WarpName>`|`essentialserver.warps.<WarpName>`|Teleport to a specific warp.|
||`essentialserver.warps.*`|Allows you to teleport to all the warps.|
||`essentialserver.warp.bypass-cooldown`|Allows you to bypass the warp cooldown.|
|`/setwarp <WarpName>`|`essentialserver.setwarp`|Add your current location as a warp.|
|`/delwarp <WarpName>`|`essentialserver.delwarp`|Delete a warp|

## Groups

### essentialserver.*
Gives permission to **all** commands within EssentialServer.
|Permission|Enabled|
|-|-|
|`essntialserver.es`|true|
|`essentialserver.gamemode`|true|
|`essentialserver.gamemode.others`|true|
|`essentialserver.help`|true|
|`essentialserver.smite`|true|
|`essentialserver.smite.others`|true|
|`essentialserver.kill`|true|
|`essentialserver.kill.others`|true|
|`essentialserver.heal`|true|
|`essentialserver.heal.others`|true|
|`essentialserver.feed`|true|
|`essentialserver.feed.others`|true|
|`essentialserver.god`|true|
|`essentialserver.god.others`|true|
|`essentialserver.clear`|true|
|`essentialserver.clear.others`|true|
|`essentialserver.fly`|true|
|`essentialserver.fly.others`|true|
|`essentialserver.burn`|true|
|`essentialserver.burn.others`|true|
|`essentialserver.spawn`|true|
|`essentialserver.spawn.others`|true|
|`essentialserver.vanish`|true|
|`essentialserver.vanish.others`|true|
|`essentialserver.tp`|true|
|`essentialserver.tp.others`|true|
|`essentialserver.tp.bypass`|true|
|`essentialserver.warp`|true|
|`essentialserver.setwarp`|true|
|`essentialserver.delwarp`|true|
|`essentialserver.warps.*`|true|
|`essentialserver.tp.bypass-cooldown`|true|
|`essentialserver.warp.bypass-cooldown`|true|