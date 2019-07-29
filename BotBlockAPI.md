The BotBlockAPI is the essential class for loading botlist sites and their API tokens to then post the Guild counts.  
Posting the guild counts is handled through the [[RequestHandler]].

## Getting started
To start, you have to load the sites and their API tokens. You can get the API token from the corresponding lists.  
You can load the sites and their token manually, tho it is recommended to use the [Builder](#builder) instead.

If you still want to load the sites manually then you have to provide a `HashMap<String, String>` with the sitename and their token.