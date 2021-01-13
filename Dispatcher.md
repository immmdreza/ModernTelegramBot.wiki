## Dispatcher

This is a method that should called to listen to updates.

If you `await` it, your code will be blocked!

```cs
Task Dispatcher(
            UpdateType[] allowed = null,
            Func<TelegramBotClient, Exception, Task> errorHandler = null, 
            Func<Update, bool> beforeHandle = null,
            CancellationToken token = default, 
            bool resetQueue = false
        )
```

### Explained
* **allowed:** is an array of `UpdateTypes` that you want your bot listen to. something like below:
```cs
var allowed = new UpdateType[] { UpdateType.Message, UpdateType.CallbackQuery };
```
So the bot only receives `Message` and `CallbackQuery` updates.

* **errorHandler:**
It's a callback method to see Exceptions occured during update handling. example below:
```cs
private static Task ErrorHandler(TelegramBotClient client, Exception exception)
{
    // do something.
}
```
* **beforeHandle:** it's a callback method too, calls before callbcak method of the Handler. it should return a `Boolean` that says, the update should pass to the handler or not. also changes are valid only in current Thread, (Every update processes in a separate thread.) it's usefull when in Multi-language cases.

* **token**: is a `CancellationToken` to stop dispatcher whenever you want.

* **resetQueue**: pass `true` is you don't like to listen to old updates.