A class which stands for a Steam user. This class cannot be instantiated directly; it must be received from a call to [`getSteamUser`](SteamCommunity#getsteamuserid-callback).

# Properties

### steamID

A `SteamID` object containing the user's SteamID. Visit a user's profile at https://steamcommunity.com/profiles/SteamID

### name

The user's current profile name (can be changed).

### onlineState

The user's current online state. One of `in-game`, `online`, or `offline`.

### stateMessage

A message describing the user's current online state. Displayed on the profile below their status.

### privacyState

One of `public`, `friendsonly`, `private`. May also be a legacy value like `friendsfriendsonly`, these should be treated as `private`.

### visibilityState

The user's visibility state relative to you, as an integer. `1` if visible, `0` if private. If `privateState` is a legacy value, this will be `1` although it should in effect be `0`.

### avatarHash

The hash of the user's avatar.

### vacBanned

`true` if the user has one or more VAC bans on record, `false` otherwise.

### tradeBanState

One of `None`, `Probation`, or `Banned`.

### isLimitedAccount

`true` if the user's account is [limited](https://support.steampowered.com/kb_article.php?ref=3330-IAGK-7663), `false` otherwise.

### customURL

The user's custom vanity URL.

### memberSince

A `Date` object for the user's account creation date (unavailable and `null` if private)

### location

The user's given location (unavailable and `null` if private or not provided)

### realName

The user's given real name (unavailable and `null` if private or not provided)

### summary

The user's profile summary (unavailable and `null` if private)

### groups

An array of `SteamID` objects for the user's joined groups.

### primaryGroup

A `SteamID` object for the user's chosen primary group.

# Methods

### getAvatarURL([size, protocol])
- `size` - Optional. One of `small` (default), `medium`, `full`
- `protocol` - Optional. One of `http://` (default), `https://`, `//` (protocol aware)

Returns a URL where you can download this user's avatar image.

### addFriend([callback])
- `callback` - Optional.
    - `err` - `undefined` on success, a string describing the error on failure

Adds the user as a friend.

### acceptFriendRequest([callback])
- `callback` - Optional.
    - `err` - `undefined` on success, a string describing the error on failure

Accepts a pending friend request from this user.

### removeFriend([callback])
- `callback` - Optional.
    - `err` - `undefined` on success, a string describing the error on failure

Removes the user from your friends list.

### blockCommunication([callback])
- `callback` - Optional.
    - `err` - `undefined` on success, a string describing the error on failure

Blocks all communication with the user.

### unblockCommunication([callback])
- `callback` - Optional.
    - `err` - `undefined` on success, a string describing the error on failure

Removes the user from your blocked list.

### comment(message[, callback])
- `message` - The message to leave on the user's profile
- `callback` - Optional.
    - `err` - `undefined` on success, a string describing the error on failure

Attempts to post a comment on the user's profile. Fails if profile is private or you don't have permission to post comments on the user's profile.