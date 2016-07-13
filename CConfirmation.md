A class which represents an outstanding confirmation on your account.

**v3.12.1 or later is required to use anything relating to confirmations**

# Properties

### id
The ID of this confirmation. This is not the same as a trade offer ID.

### key
The key for this confirmation. This is required when confirming or canceling the confirmation. This is not the same as the TOTP confirmation key.

### title
The title of this confirmation.

### receiving
A textual description of what you will receive from this confirmation, if this is a trade. If this is a market listing, then this is a string containing the list price and then the amount you will receive parenthetically. For example: `$115.00 ($100.00)`

### time
A textual description of when this confirmation was created.

### icon
The URL to your trading partner's avatar, if this is a trade. Otherwise, an empty string.

# Methods

### getOfferID(time, key, callback)
- `time` - The Unix timestamp with which the following key was generated
- `key` - The confirmation key that was generated using the preceeding time and the tag "details" (this key can be reused). You can use [`steam-totp`](https://www.npmjs.com/package/steam-totp) to generate this.
- `callback` - Called when the request completes
    - `err` - An `Error` object on failure, or `null` on success
    - `offerID` - The ID of the trade offer this is confirming, or `null` if not a confirmation for a trade offer

Gets the ID of the trade offer that this confirmation is confirming, if it's for a trade.

### respond(time, key, accept, callback)
- `time` - The Unix timestamp with which the following key was generated
- `key` - The confirmation key that was generated using the preceeding time and the tag "allow" (if accepting) or "cancel" (if declining). You can use [`steam-totp`](https://www.npmjs.com/package/steam-totp) to generate this.
- `accept` - `true` if you are accepting, `false` if you are canceling
- `callback` - Called when the request completes
    - `err` - An `Error` object on failure, or `null` on success

Accept or decline the confirmation.