Welcome to the ModernTelegramBot wiki!
# Modern Telegram.Bot

this library provides a list of extensions added to the main Telegram.Bot library to make it just easier to use.

## What provided exactly ?

### Update handling goes easy:
* Handlers _(MessageHandler, CallBackQueryHandler ...)_

  Handler are based on CallBack methods and Filters.

  Callback methods are strong typed and very easy to use.

* Attribute Handlers & Attribute Filters

  as easy as possible add every public static method that matches the required types in you entry assembly.

### Extension Methods

there are a list of methods that added to Update types to easily run Client methods.
* `ReplyText` to message object
* `Answer` & `EditMessage` & `ChangeKeys` to callbackquery object

This list needs a lot more methods.

### Content List
* [Handlers](Handlers)
* [Attributes](Attributes)
* [Dispatcher](Dispatcher)
* [Filters](Filters)

