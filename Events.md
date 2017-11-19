## Events:
The bot will respond to input from the server it is connected to. These various inputs are applied as Events - for example, when it receives a private message, it will call `on_pm` with the message object as a parameter.

Creating an event function is as simple as creating a function with the name of the Event id (e.g. `on_pm`), and the parameters as specified in the Event types below. Many Events contain shorthand parameters to make things easier. Events are _coroutines_: they require `async def` rather than `def`.

These functions are identified as Events by putting a decorator above - `@bot.event`. This will let the PSBot know it is an event, so it will call the addEvent method.

Example:
```Python
@bot.event
async def on_pm(bot, message):
    if message.author.username != bot.account.username:
        await bot.message(message.text, message.author)
```
***
## Event types:
### on_connect(self):
Executed when the bot connects to the server.

**Parameters:**
* self - (_PSBot_)
***
### on_login(self, account):
Executed when the bot logs in to an account. Note that this is activated twice because the bot is logged in to a guest account before the main account.

**Parameters:**
* self - (_PSBot_)
* account - (_Account_) The account the bot has logged in to.
***
### on_ready(self):
Executed when the bot logs in to its main account. This should be used to join rooms etc.

**Parameters:**
* self - (_PSBot_)
***
### on_pm(self, message):
Executed when the bot receives a private message.

**Parameters:**
* message - (_Message_) The message received.
***
### on_chat(self, message, rank):
Executed when a chat message that is sent after the room join timestamp is sent in one of the rooms it is in. This will ignore the messages in chat sent before it has joined, and will only take the new messages.

**Parameters:**
* message - (_Message_) The message received. Note that this contains the timestamp and the room.
* rank - (_string_) Contains a string rank, e.g. `'@'`. This is shorthand for creating a _User_ object every time a command needs to be authenticated.
***
### on_message_find(self, message, rank):
Executed when a chat message is sent to the bot from one of the rooms it is in. This will not ignore old messages sent before the bot has joined the room - for this reason this Event is **not recommended for use** (99% of the time).

**Parameters:**
* message - (_Message_) The message received. Note that this contains the timestamp and the room.
* rank - (_string_) Contains a string rank, e.g. `'@'`. This is shorthand for creating a _User_ object every time a command needs to be authenticated.
***