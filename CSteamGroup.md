A class which stands for a Steam group. This class cannot be instantiated directly; it must be received from a call to [`getSteamGroup`](https://github.com/DoctorMcKay/node-steamcommunity/wiki/SteamCommunity#getsteamgroupid-callback).

# Properties

### steamID
A `SteamID` object containing the group's SteamID. Visit a group at https://steamcommunity.com/gid/SteamID

### name
The group's name (cannot be changed)

### url
The group's URL (this can be changed). Visit a group at https://steamcommunity.com/groups/GROUPURL

### headline
The group's headline (this can be changed)

### summary
The group's summary content (this can be changed)

### avatarHash
The hash of the group's avatar

### members
How many members the group had when `getSteamGroup` was called

### membersInChat
How many group members were in group chat when `getSteamGroup` was called

### membersInGame
How many group members were in-game when `getSteamGroup` was called

### membersOnline
How many group members were online on Steam when `getSteamGroup` was called

# Methods

### getAvatarURL([size, protocol])
- `size` - What size to get the avatar at. Possible values are `full`, `medium`, or empty (small). Default empty.
- `protocol` - The protocol to use. Possible values for `protocol` are `http://`, `https://`, or `//` (protocol aware). Default `http://`.

Returns a URL where you can download this group's avatar.

### getMembers(callback)
- `callback` - Called when the member list is available
    - `err` - `null` on success, an `Error` object on failure
    - `members` - An array of `SteamID` objects

Retrieves a list of all users in this group. For large groups this could take around 30 seconds, possibly longer.

### join([callback])
- `callback` - Called when the request completes
    - `err` - `null` on success, an `Error` object on failure

Joins the group.

### leave([callback])
- `callback` - Called when the request completes
    - `err` - `null` on success, an `Error` object on failure

Leaves the group.

### postAnnouncement(headline, content[, callback])
- `headline` - The title of the announcement
- `content` - What the announcement says
- `callback` - Called when the request completes
    - `err` - `null` on success, an `Error` object on failure

Posts an announcement to the group, provided you have permission to do so.

### scheduleEvent(name, type, description, time[, server, callback])
- `name` - The event's name/headline
- `type` - See below
- `description` - A description for the event
- `time` - `null` to start it immediately, otherwise a `Date` object representing a time in the future
- `server` - If this is a game event (see below), this can be a string containing the game server's IP address or an object containing `ip` and `password` properties. If not a game event, this should be null or undefined.
- `callback` - Called when the request completes
    - `err` - `null` on success, an `Error` object on failure

Schedules a new event for the group. `type` can be one of the strings shown below, or an AppID to schedule a game-specific event.

- `ChatEvent` - Chat
- `OtherEvent` - A lil somethin somethin
- `PartyEvent` - Party!
- `MeetingEvent` - Important meeting
- `SpecialCauseEvent` - Special cause (charity ball?)
- `MusicAndArtsEvent` - Music or Art type thing
- `SportsEvent` - Sporting endeavor
- `TripEvent` - Out of town excursion

### setPlayerOfTheWeek(steamID[, callback])
- `steamID` - A `SteamID` object representing the group's new Player of the Week
- `callback` - Called when the request completes
    - `err` - `null` on success, an `Error` object on failure
    - `oldPOTW` - A `SteamID` representing the former Player of the Week
    - `newPOTW` - A `SteamID` representing the new Player of the Week

Changes the group's current Player of the Week.

### kick(steamID[, callback])
- `steamID` - A `SteamID` object representing the player to kick from the group
- `callback` - Called when the request completes
    - `err` - `null` on success, an `Error` object on failure

Kicks a player from the group.