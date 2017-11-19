# PSBot()
## Attributes:
### connected
(_boolean_)

Whether the bot is connected to the [server](https://github.com/Zeitocrab/PyRoar/wiki/PSBot#server) passed into the class.

***

### server
(_string_, defaults to URL)

The url passed into the class upon creation.

***

### account
([_Account_](https://github.com/Zeitocrab/PyRoar/wiki/Account#account))

The [_Account_](https://github.com/Zeitocrab/PyRoar/wiki/Account#account) class the bot is logged in as. This will be _None_ until the [**connect**](https://github.com/Zeitocrab/PyRoar/wiki/PSBot#connectaccount) method is executed.

***

### note_cond
(_boolean_)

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
* account - ([_Account_](https://github.com/Zeitocrab/PyRoar/wiki/Account#account)) The [_Account_](https://github.com/Zeitocrab/PyRoar/wiki/Account#account) object to log in as. Currently, this cannot be _None_.

***

### getUser(account): 
**(_coroutine_)**

Gets a [_User_](https://github.com/Zeitocrab/PyRoar/wiki/User#user) object from an [_Account_](https://github.com/Zeitocrab/PyRoar/wiki/Account#account) object.

**Parameters:**
* account - ([_Account_](https://github.com/Zeitocrab/PyRoar/wiki/Account#account)) The [_Account_](https://github.com/Zeitocrab/PyRoar/wiki/Account#account) object to get the [_User_](https://github.com/Zeitocrab/PyRoar/wiki/User#user) object from.

***

### message(text, destination): 
**(_coroutine_)**

Sends the message to the [_User_](https://github.com/Zeitocrab/PyRoar/wiki/User#user), [_Account_](https://github.com/Zeitocrab/PyRoar/wiki/Account#account) or [_Room_](https://github.com/Zeitocrab/PyRoar/wiki/Room#room). Note that you must have [joined the room](https://github.com/Zeitocrab/PyRoar/wiki/PSBot#joinroomroom) to send messages there. Also, your account must be autoconfirmed to speak in many rooms.

**Parameters:**
* text - (_string_) The text to send.
* destination - ([_Account_](https://github.com/Zeitocrab/PyRoar/wiki/Account#account), [_User_](https://github.com/Zeitocrab/PyRoar/wiki/User#user), or [_Room_](https://github.com/Zeitocrab/PyRoar/wiki/Room#room)) The destination the send the text.

***

### joinRoom(room): 
**(_coroutine_)**

Joins a PS! room.

**Parameters:**
* room - ([_Room_](https://github.com/Zeitocrab/PyRoar/wiki/Room#room)) The room to join.

***

