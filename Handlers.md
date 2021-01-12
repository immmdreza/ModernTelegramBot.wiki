# Handlers

To build a any handler you need two things, First and required one is `callback method` and second is `Filter` which is optional.

## CallBacks

All of callback functions should have there required parameters
* `TelegramBotClient` : which is the client that catches the update  
* Update type : This can be different depending on which type of Handler you chose (For example: `Message` if it's a `MessageHandler`)
* Data (`Dictionary<string, dynamic>`) : This can contains data that fetched while checking Filter (For example: `MatchesCollection` for `RegexFilter`)

Here is an example of CallBack method for `MessageHandler`:
```cs
public static async Task CallBack(TelegramBotClient client, Message message, Dictionary<string, dynamic> data)
{
    await message.ReplyText("OK");
}
```

You can make MessageHandler using only CallBack methods, but it gona handle every message since it doesn't have any filters.
```cs
TelegramBotClient bot = new TelegramBotClient("BOT_TOKEN");

var my_handler = new MessageHandler(CallBack);

bot.AddHandler(my_handler);
```
