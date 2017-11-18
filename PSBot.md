# PSBot()
## Attributes:
### connected - (_boolean_)

Whether the bot is connected to the server passed into the class

***

### server - (_string_, defaults to URL)

The server passed into the class upon creation.

***

### account - (_Account_)

The Account class the bot is logged in as. This will be _None_ until the **connect** method is executed.

***

### note_cond - (_boolean_)

If _True_, prints incoming messages from PS!; not recommended.

***

## Methods:
### \_\_init\_\_(server=URL):

The initialisation function of the PSBot class.

**Parameters:**
* server - (_string_, defaults to URL) The PS! server to connect to.

***

### connect(account):

Connects to the PS! server assigned to the PSBot. This should always be executed at the end of the file.

**Parameters:**
* account - (_Account_) The Account object to log in as. Currently, this cannot be _None_.

***

### getUser(account): (_coroutine_)

Gets a _User_ object from an _Account_ object. This is executed by the PSBot and must send and receive messages to the server, so it is a _coroutine_.

**Parameters:**
* account - (_Account_) The Account object to get the User object from.

***


