`node-steamcommunity` is split into multiple "classes" for simplicity's sake. This page lists all methods and properties available from the root of the module.

You must first instantiate an instance of `node-steamcommunity`. Example:

```js
var SteamCommunity = require('steamcommunity');
var community = new SteamCommunity();
```

# Properties

### request

**v2.1.0 or later is required to use this property**

The instance of [`request`](https://www.npmjs.com/package/request) used by `node-steamcommunity`. This will contain your login cookies if you've logged in or set cookies. The version of `request` that `node-steamcommunity` uses is defined in [package.json](https://github.com/DoctorMcKay/node-steamcommunity/blob/master/package.json) and may change at any time.

### steamID

Contains our SteamID (as a `SteamID` object) if we're logged in.

# Methods

### login(details, callback)
- `details` - An object containing our login details (see below)
- `callback` - A function which will be called once we're logged in

The structure of `details` is as follows:

```js
{
    "accountName": "your Steam account name",
    "password": "your Steam password",
    "steamguard": "your Steam Guard value", // only required if logging in with a Steam Guard authorization
    "authCode": "your Steam Guard email code" // only required if logging in with a new email auth code
}
```

If your account is protected by Steam Guard and you don't have a `sentry` value, simply login with only your `accountName` and `password`, and Steam will email you a new code. Then login again and specify that `authCode`. You'll get your `steamguard` value in the `callback`.

The parameters passed to the `callback` are as follows:
- `err` - If an error occurred, this is a string explaining the error. If your login failed due to Steam Guard, this value is `SteamGuard`.
- `sessionID` - Your session ID value. If you're using an external library, it'll know what to do with this. Otherwise, you can ignore it.
- `cookies` - An array containing your cookies. If you're using an external library, you'll need these. Otherwise, you can ignore them.
- `steamguard` - If your account is protected by Steam Guard, this is a string which can be passed to `login` as the `steamguard` property of `details`. You should treat it as an opaque string, but currently it's `YourSteamID||YourCookieValue`. You can pull `YourCookieValue` from the value of the `steamMachineAuthYourSteamID` cookie on an authorized browser if you wish.

### loggedIn(callback)
- `callback` - Called when the result is available. Has three arguments:
    - `err` - If an error occurred, this is a string explaining what happened. Otherwise, `null`.
    - `loggedIn` - `true` if you're currently logged in, `false` otherwise
    - `familyView` - `true` if you're currently in family view, `false` otherwise. If `true`, you'll need to call `parentalUnlock` with the correct PIN before you can do anything.

**v2.6.0 or later is required to use this method.**

Use this method to check whether or not you're currently logged into Steam and what your Family View status is.

### setCookies(cookies)
- `cookies` - An array of cookies (as `name=value` pair strings)

Use this to resume a previous session or to use a session that was negotiated elsewhere (using [node-steam](https://github.com/seishun/node-steam), for instance).

### getWebApiKey(domain, callback)
- `domain` - A domain name to associate with your key
- `callback` - A function to be called once the key is obtained

**v1.0.3 or later required to use this method**

Retrieves your account's [Web API key](https://steamcommunity.com/dev/apikey), and registers one if needed. Usage of this method constitutes agreement to the [Steam Web API terms of use](https://steamcommunity.com/dev/apiterms).

The callback receives up to two arguments:
- `err` - If an error occurred, this is a string explaining what happened. You'll get `Access Denied` if you attempt to retrieve an API key on a limited account.
- `key` - Your API key on success

### parentalUnlock(pin[, callback])
- `pin` - Your 4-digit Family View PIN
- `callback` - An optional callback to be invoked on completion

**v1.0.4 or later required to use this method**

If your account has Family View enabled, calling this will disable it for your current session.

If provided, the callback receives a single argument which is `null` in case of success, or a string explaining an error on failure. It will be `Incorrect PIN` if your PIN is wrong.

### getNotifications(callback)
- `callback` - Fired when the requested data is available
    - `err` - `null` on success, or a string describing an error on failure
    - `notifications` - An object containing properties for each notification type, see below

**v1.0.7 or later required to use this method**

Gets your account's notifications (the things under the green envelope button on the top-right).

The object's properties are `comments`, `items`, `invites`, `gifts`, `chat`, `trades`. The values of each property are the number of your notifications of that type.

### resetItemNotifications([callback])
- `callback` - An optional callback to be invoked on completion

**v1.0.7 or later required to use this method**

Loads your inventory page, which resets your new items notification to 0.

If provided, the callback received a single argument which is falsy in case of success, or a string explaining an error on failure.

### getSessionID()

Returns the session ID of your current session, or generates a new one if you don't have a session yet. You probably won't need to use this.

### getSteamUser(id, callback)
- `id` - Either a `SteamID` object or a user's URL (the part after `/id/`)
- `callback` - Called when the user's data is loaded and ready

Creates and returns a [`CSteamUser`](CSteamUser) object for a particular user. The `callback` receives two arguments:

- `err` - If an error occurred, this is a string explaining what happened
- `user` - A [`CSteamUser`](CSteamUser) instance

### getSteamGroup(id, callback)
- `id` - Either a `SteamID` object or a group's URL (the part after `/groups/`)
- `callback` - Called when the group's data is loaded and ready

Creates and returns a [`CSteamGroup`](https://github.com/DoctorMcKay/node-steamcommunity/wiki/CSteamGroup) object for a particular group. The `callback` receives two arguments:
- `err` - If an error occurred, this is a string explaining what happened
- `group` - A [`CSteamGroup`](https://github.com/DoctorMcKay/node-steamcommunity/wiki/CSteamGroup) instance

### getMarketItem(appid, hashName, callback)
- `appid` - The ID of the app to which this item belongs
- `hashName` - The item's `market_hash_name`
- `callback` - Called when the item data is loaded and ready

**v2.3.0 or later is required to use this method**

Creates and returns a [`CMarketItem`](https://github.com/DoctorMcKay/node-steamcommunity/wiki/CMarketItem) object for a particular item. The `callback` receives two arguments:
- `err` - If an error occurred, this is a string explaining what happened. If the item is not on the market or doesn't exist, this will be `There are no listings for this item.`.
- `item` - A [`CMarketItem`](https://github.com/DoctorMcKay/node-steamcommunity/wiki/CMarketItem) instance

### marketSearch(options, callback)
- `options` - Provide a string to just search for that string, otherwise an object with one or more of the following properties:
    - `query` - The query string to search for
    - `appid` - The AppID of the game you're searching for
    - `searchDescriptions` - `true` to also search in the descriptions of items (takes longer to search), `false` or omitted otherwise
- `callback` - Called when results are available
    - `err` - If an error occurred, this will be a string explaining what happened. If the item is not on the market or doesn't exist, this will be `There were no items matching your search. Try again with different keywords.`
    - `items` - An array of [`CMarketSearchResult`](https://github.com/DoctorMcKay/node-steamcommunity/wiki/CMarketSearchResult) instances

**v2.5.0 or later is required to use this method**

Searches the market for a particular query. If you provide an `appid` to `options`, you can also search for tags. Simply add your search tags with the tag's name being the key and the tag's internal value being the value. For example, to search for TF2 decorated weapons, you'd do this:

```js
{
    "appid": 440,
    "Quality": "paintkitweapon"
}
```