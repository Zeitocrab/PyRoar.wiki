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