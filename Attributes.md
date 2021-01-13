You can use attributes to setup handlers and filters, much easier and with open hands..

There are two kinde of attributes
* Handler Attributes
* Filter Attributes

All of these can only applied on methods ( which matches the required callback type )

## Handler Attributes

This is required and tell the library which type of Handler is this method for.

There are 3 of it for now:
* `MessageHandlerAttribute` or simplified to `MessageHandler`
* `CallBackQueryHandlerAttribute` or simplified to `CallBackQueryHandler`
* `InlineQueryHandlerAttribute` or simplified to `InlineQueryHandler`

There is nothing required by this classes constructor, but there some optional params like below:

These can also use as Arrtibute properties.
* FilterTag : it's the tag of custom filter you built and passed to `AddCustomFilter` method
* Group : which explained in [Handlers]("/Handlers") page

### FilterTag

Filter tag is for cases you don't wanna use FilterAttributes, so you can pass a FilterTag which is a `string` to the Handler attribute

#### How to ?

Build you filter something like below:
```cs
TelegramBotClient bot = new TelegramBotClient("BOT_TOKEN");


var myFilter = Filter.Command("start") + ~Filter.Private; 
```

Adn then pass it to `AddCustomFilter` method:

```cs
bot.AddCustomFilter("start_private", myFilter);
```
Note that you FilterTag is `start_private` here.

And Finally add attribute to callback method:
```cs
[MessageHandler(FilterTag = "start_private")]
public static async Task CallBack(TelegramBotClient client, Message message, Dictionary<string, dynamic> data)
{
    await message.ReplyText("OK");
}
```

### Using FilterAttribute

There is a Filter attribute for every normal filter ( read about filters [here]("/Filters") )

#### Example
```cs
[MessageHandler]
[CommandFilter("start")]
[ReplyFilter(Reverse = true)]
[PrivateFilter]
public static async Task CallBack(TelegramBotClient client, Message message, Dictionary<string, dynamic> data)
{
    await message.ReplyText("OK");
}
```

`Reverse` is Like `~` when using normal filters
