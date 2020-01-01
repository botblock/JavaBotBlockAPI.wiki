The getAction class is used to retrieve values from a bot on the different Bot lists.

> **NOTES**:
> - The requests are cached for __2 minutes__ to avoid rate limits. You may disable it (see below) but it's not recommended.
> - All methods either use String or Long.

## Disable caching
All requests performed through this class are cached by default.  
If you don't want this for some reason (i.e. you use your own caching system), you may disable the caching like this:  
```java
// "true" DISABLES the caching.
GetAction get = new GetAction(true);
```

We highly recommend to NOT disable caching as you may get rate limited without any proper delaying of the requests.

## Get complete bot info
> The returned values may be null.

The `getBotInfo(Long|String)` method is used to retrieve the full bot information stored on the different bot lists.  
This method requires the ID of the bot as either Long or String.

The retrieved data is given as `JSONObject` and may look like this:  
```json
{
    "id": "123456789012345678",
    "username": "MyBot",
    "discriminator": "1234",
    "owners": [
        "234567890123456789"
    ],
    "server_count": 100,
    "invite":"https://discordapp.com/oauth2/authorize?client_id=123456789012345678&scope=bot",
    "list_data": {
        "lbots.org": [
            {"data"},
            200
        ],
        "botlist.space": [
            {"data"},
            404
        ]
    }
}
```  
`{"data"}` will be the JSON that the corresponding bot list returns and may look different for each entry.  
The values of `username`, `discriminator`, `owners`, `server_count` and `invite` are based on the most common appearance on the different bot lists.

## Get info from all bot lists.
> You may want to only retrieve the info from a single bot list. For this should you use the [`getBotListInfo`](#get-info-from-a-specific-bot-list) method.  
> The returned values may be null.

With `getBotListInfo(Long|String)` can you retrieve the bot's information from the different bot list.
This method requires the ID of the bot as either Long or String.

The retrieved data is given as `JSONObject` and may look like this:  
```json
{
    "lbots.org": [
        {"data"},
        200
    ],
    "botlist.space": [
        {"data"},
        404
    ]
}
```
`{"data"}` will be the JSON that the corresponding bot list returns and may look different for each entry.

## Get info from a specific bot list
> The returned values may be null.

Use the `getBotListInfo(Long|String, Site|String)` to retrieve the data of the bot from a single bot list.  
This method requires the ID of the bot as either Long or String and the bot list as either Site enum or String.

The retrieved data is provided as `JSONArray` and may look like this:  
```json
[
    {"data"},
    200
]
```
`{"data"}` will be the JSON that the bot list returns and may look different for each entry.

## Get all supported bot lists
> If may want to retrieve information of a single bot list. Use the [`getBotList`](#get-a-single-bot-list) method for this instead.

The `getBotLists(String)` method allows you to retrieve information about the different API methods (endpoints) the site (and therefore BotBlock) support.  
This method requires a String for the caching.

The retrieved data is provided as `JSONObject` and may look like this:  
```json
{
    "botlist.space": {
        "api_docs": "https://docs.botlist.space/",
        "api_post": "https://api.botlist.space/v1/bots/:id",
        "api_field": "server_count",
        "api_shard_id": null,
        "api_shard_count": null,
        "api_shards": "shards",
        "api_get": "https://api.botlist.space/v1/bots/:id"
    },
    "lbots.org": {
        "api_docs": "https://lbots.org/api/docs",
        "api_post": "https://lbots.org/api/v1/bots/:id/stats",
        "api_field": "guild_count",
        "api_shard_id": "shard_id",
        "api_shard_count": "shard_count",
        "api_shards": null,
        "api_get": null
    }
}        
```

## Get a single bot list
Use `getBotList(Site|String)` to retrieve API information of a single bot list.  
This method requires a String used for the caching and either a Site enum or String.

The retrieved data is provided as `JSONObject` and may look like this (Example with lbots.org):  
```json
{
    "api_docs": "https://lbots.org/api/docs",
    "api_post": "https://lbots.org/api/v1/bots/:id/stats",
    "api_field": "guild_count",
    "api_shard_id": "shard_id",
    "api_shard_count": "shard_count",
    "api_shards": null,
    "api_get": null
}
```

## Get the OAuth invite of the bot
> The returned value is calculated on the most common appearance of the bot on the different bot lists.

Use `getInvite(Long|String)` to retrieve the OAuth link used to invite the bot to your Discord.  
This method requires the ID of the bot as either Long or String.

The retrieved data is provided as `String`.

## Get all owners of the bot.
> The returned value is calculated on the most common appearance of the bot on the different bot lists.  
> The returned values may be empty.

With the `getOwners(Long|String)` method can you retrieve a list of all owners of a bot.

The retrieved data is provided as `List<String>`.

## Get the server count of the bot.
> The returned value is calculated on the most common appearance of the bot on the different bot lists.  

Use `getServerCount(Long|String)` to retrieve the server count of the bot listed on the bot lists.

The retrieved data is provided as `Integer`.