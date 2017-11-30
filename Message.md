# Message()
## Attributes:
### content
(_string_)

The content of the message.
***
### author
(_Account_)

The sender of the message.
***
### room
(_Room_)

The room the message is sent in. __self.author__ if PM.
***
### timestamp
(_string_)

The time the message was sent. This is usually used for comparison, especially to distinguish between new messages and messages sent before joining the room.
***