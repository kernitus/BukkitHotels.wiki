## Gringotts
You can use the Gringotts plugin instead of Essentials as an economy plugin to use items instead of money.


## Receptioners
If you wish to have NPCs as receptioners you will need the following plugins:
* [Citizens 2](http://dev.bukkit.org/bukkit-plugins/citizens/)
* [CommandNPC](http://dev.bukkit.org/bukkit-plugins/cmdnpc/)
* [ChestCommands](http://dev.bukkit.org/bukkit-plugins/chest-commands/)

You must setup a menu in the ChestCommands plugin folder. An example one that works with Hotels can be found [here](http://pastebin.com/qM0kJLJZ)

You must then create a new Citizens NPC or select an already existing one.
* _/npc create &1Receptioner --type villager_

You then need to give it the command which you set under "command:" in the ChestCommands config file. From the example, that command was _/hotelpig_
* _/npc addcmd false noPerm hotelpig_

You now have an NPC that can be clicked on and will open a menu to show available rooms in a hotel and will allow you to rent them by clicking one of the items. Note that you must have already created the rooms and placed a room sign for this to work (you _can_ actually place the room signs in a hidden room in the hotel if you didn't want your users to see them, but then it would be a good idea to add in the lore of the items in the menu the price and duration of the rent)