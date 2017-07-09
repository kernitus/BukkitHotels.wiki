# Permissions

## User Permissions
Permission|Description
:------------|:-----
**`hotels.sign.use`**|Allows you to use hotel room signs
**`hotels.rent`**|Allows you to rent rooms through command
**`hotels.check`**|Allows you to see stats about your rented rooms and owned hotels
**`hotels.list.hotels`**|Allows you to see a list of all hotels
**`hotels.list.rooms`**|Allows you to see a list of all rooms in specified hotel
**`hotels.friend`**|Allows you to add/remove friends to/from your rented rooms
**`hotels.helper`**|Allows you to add/remove helpers to/from your hotels
**`hotels.createmode.user`**|Allows you to enter hotel creation mode without advanced functionality
**`hotels.create.user`**|Allows you to create a hotel within hotel ownership limit in config.yml
**`hotels.sign.create.user`**|Allows you to create hotel room signs in hotels you own
**`hotels.delete.user`**|Allows you to delete a hotel you own and connected rooms and signs if there are no renters
**`hotels.delete.rooms.user`**|Allows you to delete rooms and connected signs if you own the hotel the room is in and there is no renter
**`hotels.home.user`**|Allows you to teleport to a hotel home or home of a room you have rented
**`hotels.sethome.user`**|Allows you to create hotel homes and default room homes if in creation mode and in own hotel, else user home in rented room
**`hotels.rename.user`**|Allows you to rename a hotel you own and connected rooms and signs
**`hotels.renumber.user`**|Allows you to renumber a room and connected signs if in a hotel you own
**`hotels.sell.hotel`**|Allows you to offer for sale your hotel to another player
**`hotels.sell.room`**|Allows you to offer for sale your room to another player
**`hotels.buy.hotel`**|Allows you to purchase a hotel from another player
**`hotels.buy.room`**|Allows you to purchase a room from another player
**`hotels.reset.toggle`**|Allows you to toggle specific rooms' resetting on rent expiry (only use in creative worlds)
**At least `worldedit.selection.pos` or `worldedit.selection.*`**|Allows you to make a worldedit selection

## Admin Permissions
|Permission|Description
|:------------|:-----
**`hotels.*`**|Access to all Hotels commands
**`hotels.check.others`**|Allows you to see stats about other player's rented rooms
**`hotels.reload`**|Allows you to reload Hotels configuration files
**`hotels.createmode.admin`**|Allows you to enter hotel creation mode with advanced functionality
**`hotels.create.admin`**|Allows you to create a hotel
**`hotels.sign.create.admin`**|Allows you to create hotel room signs in any hotel
**`hotels.remove`**|Allows you to remove a player as a renter of a room
**`hotels.friends.list.admin`**|Allows you to view friend lists for rooms you are not renting
**`hotels.helper.list.admin`**|Allows you to view helper lists for hotels you do not own
**`hotels.delete.admin`**|Allows you to delete hotels and connected rooms and signs
**`hotels.delete.rooms.admin`**|Allows you to delete rooms and connected signs
**`hotels.home.admin`**|Allows you to teleport to any hotel home or room home
**`hotels.sethome.admin`**|Allows you to create hotel homes and default room homes if in creation mode in any hotel
**`hotels.rename.admin`**|Allows you to rename any hotel and connected rooms and signs
**`hotels.renumber.admin`**|Allows you to renumber a room and connected signs
**`hotels.reset.toggle.admin`**|Allows you to toggle any rooms' resetting on rent expiry
**`hotels.reset.reset`**|Allows you to reset a room