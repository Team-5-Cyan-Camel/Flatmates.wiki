## User: Document
- `username`: _String_
- `password`: _String_
- `isHost`: _Boolean_
- `roomCode`: _Room.\_id_
- `email`: _String_,
- `name`: _String_
- `phoneNumber`: _String_,
- `sessionID`: _String_,

## Room: Document
- `host`: _User._id_
- `rosters`: [_Roster_]
- `users`: [_User.\_id_]

## Roster: Subdocument
- `title`: _String_
- `tasks`: [_Task_]
- `assignedUsers`: [_User.\_id_]

## Task: Subdocument
- `title`: _String_
- `description`: _String_
- `userIndex`: _Number_
