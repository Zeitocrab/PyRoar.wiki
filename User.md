# User()
## Attributes
### username
(_string_)

The username (not nickname) of the _User_.
***
### avatar
(_string_)

The avatar id, e.g. `"283"`. For a custom avatar this will be `"#user"`.
***
### rooms
(_list_ containing [_string_])

An array containing all of the roomids of the rooms the [_User_](https://github.com/Zeitocrab/PyRoar/wiki/User#user) is in. Note these are not [_Room_](https://github.com/Zeitocrab/PyRoar/wiki/Room#room) objects.
***
### ranks
(_dictionary_ containing [_string_]:[_string_])

A dictionary containing _string_ keys of the roomids, with _string_ values of their rank in the room, e.g.
`{'ou':'+','lobby':'%'}` Note that these are roomids, not [_Room_](https://github.com/Zeitocrab/PyRoar/wiki/Room#room) objects.
***
### global_rank
(_string_)

The [_User_](https://github.com/Zeitocrab/PyRoar/wiki/User#user)'s global rank on PS!
***
