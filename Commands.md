# Commands

| Command      | User/Admin    | Description
|:-------------|:-------------:|:-----------
|**/hotels**     | Admin | Shows how to access other features
|**/hotels help**      | Admin      |   Shows help pages
|**/hotels commands** | User      |    Shows available commands (depending on permissions)
|**/hotels friend/f [add/remove] [hotelName] [roomNum] [playerName]**|User|Adds/removes player from the friend list for specified rented room - Player will be able to access the room like the owner
|**/hotels friend/f [list] [hotelName] [roomNum]**|User|Lists players in the friend list for specified rented room
|**/hotels sethome**|User|Allows you to set a hotel home and default room home if in creation mode, else a user home for their rented room
|**/hotels home/hm [hotelName] <roomNum>**|User|Allows you to teleport to a hotel or room home
|**/hotels list <worldName>**|User|Lists all hotels in current/specified world
|**/hotels rlist [hotelName] <worldName>**|User|Lists all rooms in specified hotel in current/specified world
|**/hotels check <playerName>**|User|Lists all rooms rented by you/specified player
|**/hotels creationmode/cm [enter/exit]**|Admin|Enter/exit hotels creation mode
|**/hotels creationmode/cm reset**|Admin|Resets inventory files in case something goes wrong
|**/hotels create/c [hotelName]**|Admin|Create a hotel with current selection
|**/hotels room [hotelName] [roomNum]**|Admin|Create room with current selection within specified hotel
|**/hotels delete [hotelName]**|Admin|Delete specified hotel
|**/hotels delr [hotelName] [roomNum]**|Admin|Deletes specified room
|**/hotels rename/ren [oldName] [newName]**|Admin|Renames specified hotel
|**/hotels renum [hotelName] [oldNum] [newNum]**|Admin|Renumbers specified room
|**/hotels reload**|Admin|Reloads all Hotels configuration files
|**/hotels remove [hotelName] [playerName]**|Admin|Removes specified player from being owner of specified room