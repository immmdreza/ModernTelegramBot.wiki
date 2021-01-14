# Filters
Filters should be added to the handlers to filter updates base on it.

There are currently several filters available to use:

* `RegexFilter` : filters updates text by regex pattern you like, this can be applied on `Message.Text`, `CallbackQuery.Data`, `InlineQuery.Query` and etc.
**Example**:
```cs
var myFilter = new RegexFilter(new Regex(@"^hello", RegexOptions.IgnoreCase));
```
or using Static class one:
```cs
var myFilter = Filter.Regex(new Regex(@"^hello", RegexOptions.IgnoreCase));
```
You have a `MatchesCollection` in data Dictionary in callback methods with key: regex
* `CommandFilter` : Filters messages text if they have a telegram command structure (This filter has several constructors)
**Example**:
```cs
var myFilter = new CommandFilter("start", new char[] { '/', '!' });
```
Messages with text below will capture by this filter:

`/start` , `/start [any args]`, `/StaRt`, `/start@BotUsername`, `!start` and so on.

Command args are available at data Dictionary in callback methods with key: args

Simple usage
```cs
var myFilter = Filter.Command("start");
``` 
* `FromUserFilter`
* `FromChatFilter`
Filters sender on chat.

* `GroupFilter` : Only updates from groups
* `PrivateFilter` : Only updates from private chats
* `ReplyFilter` : Only messages which replied.
* `TextMessageFilter` : Filter a text message based on it's text

### Attribute Filters
All Filters are available using attributes on callback methods.

### Custom Filter
You can make your own filter. Simply make a class that inherit from `Filter` class.
Then override the `ShouldProcess` method.



 