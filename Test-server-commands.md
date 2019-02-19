| Command name  | Syntax  | Description  |
|---|---|---|
|additem | .additem #itemid/#itemlink #itemcount | Adds the specified number of items of id #itemid (or exact (!) name $itemname in brackets, or link created by shift-click at item in inventory or recipe) to your or selected character inventory. If #itemcount is omitted, only one item will be added. |
| appear | .appear $charactername | Teleport to the given character. Either specify the character name or click on the character's portrait, e.g. when you are in a group.
| aura | .aura #spellID | 
| bank | .bank | Show your bank inventory.
| cooldown | .cooldown [#spell_id] | Remove all (if spell_id not provided) or #spel_id spell cooldown from selected character or you (if no selection).
| debug threatlist | .debug threatlist | Prints out the current threatlist of the targetted creature.
| debug threatunitlist | .debug threatunitlist | Prints out the hostil refs of the targetted unit.
| go creature | .go creature #spawnID | 
| go creature id | .go creature id #creatureID | 
| go xyz | .go xyz #x #y #z [#mapid] | Teleport player to point with (#x,#y,#z) coordinates at ground(water) level at map #mapid or same map if #mapid not provided.
| gps | .gps | Display the position information for a selected character or creature. Position information includes X, Y, Z, and orientation, map Id and zone Id
| help | .help [$command] | Display usage instructions for the given $command. If no $command provided show list available commands.
| list auras | .list auras | List selected unit auras.
| lookup item | .lookup item $itemname | Looks up an item by $itemname, and returns all matches with their Item ID's.
| lookup tele | .lookup tele $substring | Search and output all .tele command locations with provide $substring in name.
| maxskill | .maxskill | Sets all skills of the targeted player to their maximum values for its current level.
| npc info | .npc info | Display a list of details for the selected creature.
| password | .password $current_password $new_password $new_password | Change account password.
| pet happy | .pet happy | Set pet happiness to maximum.
| repairitems | .repairitems | Repair all selected player's items.
| revive | .revive | Revive the selected player. If no player is selected, it will revive you. (you can revive yourself by talking in guild instead of say)
| server info | .server info | Display server version and the number of connected players.
| server motd | server motd | Show server Message of the day.
| tele | .tele #location | Teleport player to a given location. Use `.lookup tele` to search existing tele locations.
