The BotBlockAPI is the essential class for loading botlist sites and their API tokens to then post the Guild counts.  
Posting the guild counts is handled through the [[PostAction]] class.

## Getting started
To start, you have to load the sites and their API tokens. You can get the API token from the corresponding lists.  
You can load the sites and their token manually, tho it is recommended to use the [Builder](#builder) instead.

If you still want to load the sites manually then you have to provide a `HashMap<String, String>` with the sitename and their token.

#### Example
```java
private Map<String, String> botSites = new HashMap<>();

botSites.put("lbots.org", "MyT0k3N.1")
botSites.put("botlist.space", "MyT0k3N.2")

BotBlockAPI api = new BotBlockAPI(botSites);
```

You can also use `BotBlockAPI(Map, Integer)` to set a updateDelay for the auto-post option of the RequestHandler.

## Builder
The Builder is a internal class inside the BotBlockAPI to create an instance of BotBlockAPI easy and fast.  
The class offers the following methods to use:

### `addAuthToken(Site, String)`
> **Required**: Yes (You have to use it at least once)

Adds the provided [Site](https://github.com/botblock/JavaBotBlockAPI/blob/master/src/main/java/com/andre601/javabotblockapi/Site.java) and token to the HashMap.

### `addAuthToken(String, String)`
> **Required**: Yes (You have to use it at least once)

Adds the provided Site and token to the HashMap.  
A list of all supported sites can be found on the [API doc of BotBlock](https://botblock.org/api/docs#count)

### `setAuthTokens(HashMap<String, String>)`
> **Required**: Yes (When you didn't use [`addAuthToken(..., String)`](#addauthtokensite-string) at least once.)

Similar to `addAuthToken` but instead directly sets the HashMap.  
This will overwrite every previously set entry.

### `setUpdateInterval(Integer)`
> **Required**: No. (Default is 30 minutes)

Sets the delay in which the auto-post option should post the guild counts to the BotBlock API.  
The minimum delay is 2 minutes. Anything below this number will throw an `IllegalArgumentException`.

### `build()`
> **Required**: Yes

Builds the Instance of the BotBlockAPI with the previously set information.