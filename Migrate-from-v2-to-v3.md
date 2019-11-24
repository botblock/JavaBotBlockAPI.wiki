[RequestHandler]: https://github.com/botblock/JavaBotBlockAPI/blob/master/src/main/java/com/andre601/javabotblockapi/RequestHandler.java
[PostAction]: https://github.com/botblock/JavaBotBlockAPI/blob/master/src/main/java/com/andre601/javabotblockapi/requests/PostAction.java
[GetAction]: https://github.com/botblock/JavaBotBlockAPI/blob/master/src/main/java/com/andre601/javabotblockapi/requests/GetAction.java
[RatelimitedExceptions]: https://github.com/botblock/JavaBotBlockAPI/blob/master/src/main/java/com/andre601/javabotblockapi/exceptions/RatelimitedException.java

Version 3 (Just called v3) brought a lot of changes which will break the code of many people.  
Old methods are still supported but will be removed in a later release.

This page helps you changing your code to work with the new method(s).

## Deprecated methods, classes and similar.
The [RequestHandler] class located under `com.andre601.javabotblockapi` was deprecated as the content of it was split up into two separate classes used for their respective methods (Actions).  
If you used POST methods will you now need to move to the [PostAction] class. If you used GET methods, will you need to move to the [GetAction] class.  
Both are located under `com.andre601.javabotblockapi.requests`.

Another thing that got deprecated is the Site enum-entry `DISCORDBOTS_ORG` as it was replaced with `TOP_GG` which is the new domain of discordbots.org.

## Renamed methods
A lot of methods got renamed to make more sense with their naming.  
- `GetAll` is now `getBotInfo`
- `getBotInfo` and `getBotInfos` got renamed to `getBotListInfo`
- `startAutoPosting` was renamed to `enableAutoPost` and
- `disableAutoPosting` was renamed to `disableAutoPost`

## Removed methods
All GET methods (Now located in the [GetAction] class) which used an instance of either JDA or ShardManager got removed as the GET methods only needed the bot's ID at most and using a JDA or ShardManager instance was kind of overkill.

## Added methods
The methods `getInvite` and `getServerCount` were added to the [GetAction] class.  
Both require the bot's ID as either Long or String and return a String (OAuth invite) or integer (server count) respectively.

## Other changes
GET methods should now return `null` instead of throwing errors. There might still be cases where an error might get thrown. For example can [RatelimitedExceptions] still appear if you don't use the caching of the API to prevent this.